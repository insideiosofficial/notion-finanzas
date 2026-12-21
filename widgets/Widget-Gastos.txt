// Variables used by Scriptable.
// These must be at the very top of the file. Do not edit.
// icon-color: blue; icon-glyph: sf:wand.and.stars;
// Widget Gastos 1.8.3 · insideIOS
// Ejecuta una vez en Scriptable. Nunca incluyas credenciales en el código.
const VERSION = "2025-09-03";
const KEY = "isideios.finanzas.v18." + Script.name();
const CACHE_KEY = KEY + ".totales";
let DB, NOTION_URL;
const COLORS = ["#729FE5", "#E3C16E", "#78BD96"];
const RING_COLORS = ["#EEE6FF", "#A2B5D9", "#B47D46", "#5A8772"];
const MONTHS = ["Enero","Febrero","Marzo","Abril","Mayo","Junio","Julio","Agosto","Septiembre","Octubre","Noviembre","Diciembre"];

async function notion(token, path, body) {
  const stage = path.startsWith("databases/") ? "Base de datos" :
    body ? "Consulta de gastos" : "Fuente de datos";
  const req = new Request("https://api.notion.com/v1/" + path);
  req.method = body ? "POST" : "GET";
  req.headers = {
    Authorization: "Bearer " + token,
    "Notion-Version": VERSION,
    "Content-Type": "application/json"
  };
  if (body) req.body = JSON.stringify(body);
  req.timeoutInterval = 15;
  req.onRedirect = () => null;
  let json;
  try { json = await req.loadJSON(); }
  catch (_) {
    const error = new Error(stage + " · No se pudo consultar Notion.");
    error.status = req.response ? req.response.statusCode : 0;
    throw error;
  }
  const status = req.response ? req.response.statusCode : 200;
  if (status >= 400 || json.object === "error") {
    const code = json.status || status;
    const message = {
      401: "Token no válido. Abre el script y reconfigura Notion.",
      403: "La conexión no tiene permiso de lectura.",
      404: "Revisa el acceso a Gastos y el enlace de tu propia tabla.",
      429: "Notion ha limitado temporalmente las consultas."
    }[code] || ("Error de Notion: " + code);
    const error = new Error(stage + " · " + code + " · " + message);
    error.status = code;
    throw error;
  }
  return json;
}

function monthKey(date) {
  return date.getFullYear() + "-" + String(date.getMonth() + 1).padStart(2, "0");
}
function monthsFor(now) {
  return [-2,-1,0].map(offset => {
    const date = new Date(now.getFullYear(), now.getMonth() + offset, 1);
    const name = MONTHS[date.getMonth()];
    return { key: monthKey(date), name, short: name.slice(0,3).toUpperCase(), cents: 0 };
  });
}
function dateKey(value) {
  if (!value) return null;
  if (/^\d{4}-\d{2}-\d{2}$/.test(value)) return value.slice(0,7);
  const date = new Date(value);
  return Number.isNaN(date.getTime()) ? null : monthKey(date);
}
function money(cents) {
  const sign = cents < 0 ? "-" : "";
  const number = (Math.abs(cents) / 100).toFixed(2).split(".");
  return sign + number[0].replace(/\B(?=(\d{3})+(?!\d))/g, ".") + "," + number[1];
}

async function getTotals(token, now, savedSource) {
  let source, schema;
  // El atajo ya resolvió la fuente. Verifica su base antes de consultar filas.
  if (savedSource) {
    try {
      const id = databaseId(savedSource);
      const candidate = await notion(token, "data_sources/" + id);
      if (candidate.parent?.database_id &&
          databaseId(candidate.parent.database_id) === DB) {
        schema = candidate;
        source = {id, name: candidate.title?.map(t => t.plain_text).join("")};
      }
    } catch (e) {
      if (e.status !== 404) throw e;
    }
  }
  if (!schema) {
    const db = await notion(token, "databases/" + DB);
    const sources = db.data_sources || [];
    const matches = sources.filter(s =>
      (s.name || "").trim().replace(/^📉\s*/,"").toLowerCase() === "gastos");
    source = sources.length === 1 ? sources[0] : matches.length === 1 ? matches[0] : null;
    if (!source) throw Error("No se ha podido identificar la fuente Gastos.");
    schema = await notion(token, "data_sources/" + source.id);
  }
  if (!schema.properties || schema.properties.Fecha?.type !== "date" ||
      schema.properties.Importe?.type !== "number") {
    throw new Error("Revisa las propiedades Fecha e Importe.");
  }

  const months = monthsFor(now);
  const categories = new Map();
  let categoryOK = schema.properties["Categoría"]?.type === "select";
  const start = new Date(now.getFullYear(), now.getMonth() - 2, 1);
  const end = new Date(now.getFullYear(), now.getMonth() + 1, 1);
  // Margen para fechas sin hora en cualquier huso. La selección final usa dateKey.
  start.setDate(start.getDate() - 1);
  end.setDate(end.getDate() + 1);
  let cursor = null, skipped = 0;

  do {
    const body = {
      page_size: 100,
      filter: { and: [
        { property: "Fecha", date: { on_or_after: start.toISOString() } },
        { property: "Fecha", date: { before: end.toISOString() } }
      ]}
    };
    if (cursor) body.start_cursor = cursor;
    const response = await notion(token, "data_sources/" + source.id + "/query", body);
    if (!Array.isArray(response.results)) throw new Error("Respuesta de Notion inesperada.");
    for (const page of response.results) {
      if (page.object !== "page" || page.archived || page.in_trash) continue;
      const props = page.properties || {};
      if (!props.Fecha || !props.Importe) throw new Error("Notion no devolvió Fecha e Importe.");
      const key = dateKey(props.Fecha.date?.start);
      const month = months.find(m => m.key === key);
      const amount = props.Importe.number;
      if (!month) continue;
      if (typeof amount !== "number" || !Number.isFinite(amount)) { skipped++; continue; }
      const cents = Math.round(amount * 100);
      month.cents += cents;

      if (month.key === months[2].key && categoryOK) {
        const property = props["Categoría"];
        if (!property || property.type !== "select") {
          categoryOK = false;
        } else {
          const label = property.select?.name || "Sin categoría";
          categories.set(label, (categories.get(label) || 0) + cents);
        }
      }
    }
    cursor = response.has_more ? response.next_cursor : null;
    if (response.has_more && !cursor) throw new Error("No se pudieron leer todos los gastos.");
  } while (cursor);

  return {
    sourceId: databaseId(source.id),
    sourceName: source.name || "Sin nombre",
    months,
    categories: categoryOK
      ? Array.from(categories, ([name, cents]) => ({ name, cents }))
      : null,
    updated: now.toISOString(),
    skipped
  };
}

function addLabel(stack, value, size, color, bold = false) {
  const label = stack.addText(String(value));
  label.font = bold ? Font.boldSystemFont(size) : Font.mediumSystemFont(size);
  label.textColor = new Color(color);
  label.lineLimit = 1;
  label.minimumScaleFactor = 0.6;
  return label;
}

function addHeader(widget, title = "GASTOS MENSUALES") {
  const header = widget.addStack();
  header.layoutHorizontally();
  header.centerAlignContent();

  addLabel(header, title, 11, "#A5A9B6", true);
  header.addSpacer();

  if (typeof header.setAction === "function") {
    const refresh = header.addStack();

    refresh.layoutHorizontally();
    refresh.centerAlignContent();
    refresh.setPadding(1, 5, 1, 5);

    const symbol = SFSymbol.named("arrow.clockwise");
    const icon = refresh.addImage(symbol.image);

    icon.imageSize = new Size(15, 15);
    icon.tintColor = new Color("#A5A9B6");

    refresh.setAction("Actualizar gastos", { id: "refresh" });

  } else if (typeof header.addRefreshButton === "function") {
    header.addRefreshButton("↻");
  }
}

function chart(months, width) {
  const ctx = new DrawContext();
  ctx.size = new Size(width, 100);
  ctx.opaque = false;
  ctx.respectScreenScale = true;
  ctx.setTextAlignedCenter();

  const upper = Math.max(0, ...months.map(m => m.cents), 1);
  const lower = Math.min(0, ...months.map(m => m.cents));
  const span = upper - lower;
  const plotHeight = 55;
  const baseline = 16 + plotHeight * upper / span;
  const column = width / months.length;
  const barWidth = Math.min(38, column * 0.62);

  ctx.setFillColor(new Color("#3E424D"));
  ctx.fillRect(new Rect(0, baseline, width, 1));

  months.forEach((m, i) => {
    const x = i * column;
    const barHeight = Math.abs(m.cents) / span * plotHeight;
    const barTop = m.cents >= 0 ? baseline - barHeight : baseline;

    if (barHeight > 0) {
      const radius = Math.min(4, barHeight / 2, barWidth / 2);
      const path = new Path();
      path.addRoundedRect(
        new Rect(x + (column - barWidth) / 2, barTop, barWidth, barHeight),
        radius, radius
      );
      ctx.addPath(path);
      ctx.setFillColor(new Color(COLORS[i]));
      ctx.fillPath();
    }

    const value = money(m.cents);
    const fontSize = value.length > 9 ? 8 : 10;
    ctx.setFont(i === 2 ? Font.boldSystemFont(fontSize) : Font.mediumSystemFont(fontSize));
    ctx.setTextColor(new Color(i === 2 ? "#FFFFFF" : "#E4E6EB"));
    const labelY = m.cents >= 0 ? barTop - 14 : barTop + barHeight + 1;
    ctx.drawTextInRect(value, new Rect(x, labelY, column, 13));

    ctx.setFont(i === 2 ? Font.boldSystemFont(11) : Font.mediumSystemFont(11));
    ctx.setTextColor(new Color(i === 2 ? "#FFFFFF" : "#A5A9B6"));
    ctx.drawTextInRect(m.short, new Rect(x, 86, column, 14));
  });

  return ctx.getImage();
}

function leftLabel(stack, value, size, color, bold = false) {
  const row = stack.addStack();
  row.layoutHorizontally();
  addLabel(row, value, size, color, bold);
  row.addSpacer();
}

function makeWidget(data, stale = false) {
  const w = baseWidget("GASTOS MENSUALES", stale);
  const small = config.widgetFamily === "small";
  const current = data.months[2];
  const previous = data.months[1];

  if (!small) w.addSpacer();
  const middle = w.addStack();
  middle.layoutHorizontally();
  middle.centerAlignContent();

  const fullWidth = contentWidth(small);
  const leftWidth = small ? fullWidth : Math.round(fullWidth * 0.43);
  const chartWidth = fullWidth - leftWidth - 10;

  const left = middle.addStack();
  left.layoutVertically();
  left.size = new Size(leftWidth, 0);

  leftLabel(left, current.name + " " + current.key.slice(0, 4), 12, "#C6C9D2");
  left.addSpacer(3);
  leftLabel(left, money(current.cents) + " €", small ? 25 : 30, "#FFFFFF", true);
  left.addSpacer(small ? 4 : 9);
  leftLabel(left, small ? previous.name : "Mes anterior completo", 11, "#A5A9B6");
  leftLabel(left, money(previous.cents) + " €", 15, "#E4E6EB", true);

  if (!small) {
    middle.addSpacer(10);
    const image = middle.addImage(chart(data.months, Math.round(chartWidth * 100 / 82)));
    image.imageSize = new Size(chartWidth, 82);
    image.resizable = true;
  }

  addFooter(w, data, stale, small ? 10 : 11);
  return w;
}

function addFooter(w, data, stale, size = 9) {
  w.addSpacer();
  const footer = w.addStack();
  const d = new Date(data.updated);
  const time = String(d.getHours()).padStart(2,"0") + ":" + String(d.getMinutes()).padStart(2,"0");
  const updated = addLabel(footer, (stale ? "Sin actualizar · " : "Actualizado · ") + time,
    size, stale ? "#E3C16E" : "#A5A9B6");
  if (size > 9) updated.minimumScaleFactor = 0.9;
  if (data.skipped) {
    footer.addSpacer();
    addLabel(footer, data.skipped + " sin importe", 9, "#E3C16E");
  }
}

function readSettings(input, budget = 0) {
  const parameter = String(input ?? "")
    .trim().toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "")
    .replace(/\s*:\s*/g, ":");

  if (!parameter || parameter === "resumen") {
    return { design: "resumen" };
  }

  if (parameter === "categorias" || parameter === "categorias:barras") {
    return { design: "categorias" };
  }

  if (parameter === "categorias:circulo") {
    return { design: "categorias-circulo" };
  }

  if (parameter === "presupuesto") {
    if (!budget) throw Error("Fija el presupuesto en Scriptable o usa presupuesto:300.");
    return { design: "presupuesto", budget };
  }
  const match = parameter.match(/^presupuesto\s*:\s*(\d+(?:[.,]\d{1,2})?)$/);
  if (match) {
    const cents = Math.round(Number(match[1].replace(",", ".")) * 100);
    if (Number.isSafeInteger(cents) && cents > 0) {
      return { design: "presupuesto", budget: cents };
    }
  }

  throw new Error("Parámetro: resumen, categorias:barras, categorias:circulo o presupuesto:300");
}

function baseWidget(title, stale) {
  const w = new ListWidget();
  w.backgroundColor = new Color("#17191E");
  w.setPadding(10, 14, 10, 14);
  w.url = NOTION_URL;
  w.refreshAfterDate = new Date(Date.now() + (stale ? 10 : 30) * 60000);
  addHeader(w, title);
  w.addSpacer(4);
  return w;
}

// Ancho útil aproximado de los widgets del iPhone.
function contentWidth(small) {
  const size = Device.screenSize();
  const portrait = Math.min(size.width, size.height);
  if (small) {
    return Math.max(100, Math.min(140, Math.floor(portrait * 0.39 - 30)));
  }
  return Math.max(230, Math.min(310, Math.floor(portrait * 0.84 - 34)));
}

function roundedRect(ctx, width, height, color) {
  if (width <= 0) return;
  const radius = Math.min(width, height) / 2;
  const path = new Path();
  path.addRoundedRect(new Rect(0, 0, width, height), radius, radius);
  ctx.addPath(path);
  ctx.setFillColor(new Color(color));
  ctx.fillPath();
}

function progressImage(width, height, fraction, color) {
  const ctx = new DrawContext();
  ctx.size = new Size(width, height);
  ctx.opaque = false;
  ctx.respectScreenScale = true;
  roundedRect(ctx, width, height, "#363941");
  const filled = width * Math.max(0, Math.min(1, fraction));
  roundedRect(ctx, filled, height, color);
  return ctx.getImage();
}

function makeBudgetWidget(data, budget, stale) {
  const current = data.months[2];
  const spent = current.cents;
  const remaining = budget - spent;
  const ratio = spent / budget;
  const color = remaining < 0 ? "#FF7979" :
    ratio >= 0.8 ? "#E3C16E" : "#78BD96";
  const w = baseWidget("PRESUPUESTO · " + current.short, stale);
  const small = config.widgetFamily === "small";

  if (!small) w.addSpacer();
  const amounts = w.addStack();
  if (small) amounts.layoutVertically();
  else amounts.layoutHorizontally();

  const left = amounts.addStack();
  left.layoutVertically();
  addLabel(left, "Gastado", 12, "#A5A9B6");
  addLabel(left, money(spent) + " €", small ? 21 : 26, "#FFFFFF", true);

  if (small) amounts.addSpacer(4);
  else amounts.addSpacer();

  const right = amounts.addStack();
  right.layoutVertically();
  addLabel(right, remaining < 0 ? "Exceso" : "Disponible", 12, "#A5A9B6");
  addLabel(right, money(Math.abs(remaining)) + " €", small ? 17 : 26, color, true);

  if (small) w.addSpacer(6);
  else w.addSpacer();

  const width = contentWidth(small);
  const bar = w.addImage(progressImage(width, 10, ratio, color));
  bar.imageSize = new Size(width, 10);
  bar.cornerRadius = 5;
  w.addSpacer(5);

  const percentage = (ratio * 100).toFixed(1).replace(".", ",") + " %";
  const details = w.addStack();
  if (small) details.layoutVertically();
  else details.centerAlignContent();

  addLabel(details, percentage + " consumido", 11, color, true);
  if (!small) details.addSpacer();
  addLabel(details, "Límite: " + money(budget) + " €", 11, "#A5A9B6");

  addFooter(w, data, stale);
  return w;
}

function categoryRows(categories, limit) {
  const ordered = categories.filter(c => c.cents !== 0)
    .sort((a, b) => Math.abs(b.cents) - Math.abs(a.cents) ||
      a.name.localeCompare(b.name));
  if (ordered.length <= limit) return ordered;
  const top = ordered.slice(0, limit - 1);
  const rest = ordered.slice(limit - 1);
  top.push({
    name: "Resto (" + rest.length + ")",
    cents: rest.reduce((sum, item) => sum + item.cents, 0)
  });
  return top;
}

function makeCategoryWidget(data, stale) {
  if (!Array.isArray(data.categories)) {
    throw new Error("No hay datos de Categoría. Revisa la propiedad o actualiza el widget.");
  }

  const current = data.months[2];
  const w = baseWidget("CATEGORÍAS · " + current.short, stale);
  const small = config.widgetFamily === "small";
  const entries = categoryRows(data.categories, small ? 3 : 4);

  const total = w.addStack();
  total.centerAlignContent();
  addLabel(total, money(current.cents) + " €", small ? 20 : 22, "#FFFFFF", true);
  if (!small) {
    total.addSpacer();
    addLabel(total, "Total mensual", 11, "#A5A9B6");
  }

  if (small || entries.length >= 4) w.addSpacer(3);
  else w.addSpacer();

  if (entries.length === 0) {
    addLabel(w, "Sin gastos por categoría", 11, "#A5A9B6");
  } else {
    const max = Math.max(1, ...entries.map(c => Math.abs(c.cents)));
    const hasCredit = entries.some(c => c.cents < 0);
    const colors = ["#8B5CF6", "#60A5FA", "#E3C16E", "#78BD96"];

    const fullWidth = contentWidth(small);
    const labelWidth = small ? 0 : 94;
    const valueWidth = small ? 0 : 83;
    const gap = 8;
    const barWidth = Math.max(30, fullWidth - labelWidth - valueWidth - gap * 2);
    const rowGap = entries.length >= 4 ? 2 : 6;

    entries.forEach((c, i) => {
      const row = w.addStack();
      row.layoutHorizontally();
      row.centerAlignContent();

      const name = row.addStack();
      name.layoutHorizontally();
      if (!small) name.size = new Size(labelWidth, 0);
      addLabel(name, c.name, small ? 10 : 12, "#E4E6EB");
      if (!small) name.addSpacer();

      if (!small) {
        row.addSpacer(gap);

        const bar = row.addImage(progressImage(
          barWidth, 7,
          Math.abs(c.cents) / max,
          c.cents < 0 ? "#FF7979" : colors[i % colors.length]
        ));
        bar.imageSize = new Size(barWidth, 7);
        bar.cornerRadius = 3.5;
        row.addSpacer(gap);

        const value = row.addStack();
        value.layoutHorizontally();
        value.size = new Size(valueWidth, 0);
        value.addSpacer();
        addLabel(value, money(c.cents) + " €", 12, "#FFFFFF", true);
      } else {
        row.addSpacer();
        addLabel(row, money(c.cents) + " €", 10, "#FFFFFF", true);
      }

      if (i < entries.length - 1) w.addSpacer(small ? 2 : rowGap);
    });

    if (hasCredit && !small) {
      w.addSpacer(2);
      addLabel(w, "Barras por magnitud · importes netos", 8, "#A5A9B6");
    }
  }

  addFooter(w, data, stale);
  return w;
}

// Segmentos del anillo con extremos redondeados y separación visible.
function ringSegment(ctx, center, outer, inner, start, end, color, round = false) {
  const middle = (outer + inner) / 2;
  const half = (outer - inner) / 2;
  const capAngle = Math.asin(half / middle);
  const rounded = round && end - start > 2 * capAngle + 0.035;
  if (rounded) {
    start += capAngle;
    end -= capAngle;
  }

  const steps = Math.max(2, Math.ceil((end - start) * 32));
  const points = [];
  for (let i = 0; i <= steps; i++) {
    const a = start + (end - start) * i / steps;
    points.push(new Point(center + outer * Math.cos(a),
      center + outer * Math.sin(a)));
  }
  if (rounded) {
    for (let i = 1; i <= 16; i++) {
      const a = end + Math.PI * i / 16;
      points.push(new Point(
        center + middle * Math.cos(end) + half * Math.cos(a),
        center + middle * Math.sin(end) + half * Math.sin(a)));
    }
  }
  for (let i = steps; i >= 0; i--) {
    const a = start + (end - start) * i / steps;
    points.push(new Point(center + inner * Math.cos(a),
      center + inner * Math.sin(a)));
  }
  if (rounded) {
    for (let i = 1; i <= 16; i++) {
      const a = start + Math.PI + Math.PI * i / 16;
      points.push(new Point(
        center + middle * Math.cos(start) + half * Math.cos(a),
        center + middle * Math.sin(start) + half * Math.sin(a)));
    }
  }
  points.push(points[0]);
  const path = new Path();
  path.addLines(points);
  ctx.addPath(path);
  ctx.setFillColor(new Color(color));
  ctx.fillPath();
}

function canvasLabel(ctx, value, x, y, width, height, size, color, bold, align) {
  ctx.setFont(bold ? Font.boldSystemFont(size) : Font.mediumSystemFont(size));
  ctx.setTextColor(new Color(color));
  if (align === "right") ctx.setTextAlignedRight();
  else if (align === "center") ctx.setTextAlignedCenter();
  else ctx.setTextAlignedLeft();
  ctx.drawTextInRect(String(value), new Rect(x, y, width, height));
}

function fitCategoryName(name, width, size) {
  // Estimación conservadora para nombres largos en pantallas estrechas.
  const limit = Math.max(3, Math.floor(width / (size * 0.58)));
  return name.length > limit ? name.slice(0, limit - 1) + "…" : name;
}

function donutChart(entries, total, width) {
  const height = 100;
  const ctx = new DrawContext();
  ctx.size = new Size(width, height);
  ctx.opaque = false;
  ctx.respectScreenScale = true;

  const center = 50;
  const outer = 47;
  const inner = 36;
  let start = -Math.PI / 2;

  ringSegment(ctx, center, outer, inner, start,
    start + Math.PI * 2, "#363941");

  if (total > 0) {
    entries.forEach((entry, i) => {
      const sweep = entry.cents / total * Math.PI * 2;
      if (sweep <= 0) return;
      const gap = entries.length === 1 ? 0 : Math.min(0.085, sweep * 0.20);
      ringSegment(ctx, center, outer, inner,
        start + gap / 2, start + sweep - gap / 2,
        RING_COLORS[i % RING_COLORS.length], entries.length > 1);
      start += sweep;
    });
  }

  const amount = money(total);
  const amountSize = Math.max(7, Math.min(16, 62 / (amount.length * 0.62)));

  canvasLabel(ctx, "TOTAL (€)", 12, 31, 76, 14, 9, "#A5A9B6", true, "center");
  canvasLabel(ctx, amount, 14, 46, 72, 22, amountSize, "#FFFFFF", true, "center");

  const legendX = 113;
  const legendWidth = width - legendX;
  if (total <= 0) {
    canvasLabel(ctx, "Sin gastos", legendX, 37, legendWidth, 18, 14, "#E4E6EB", true, "left");
    canvasLabel(ctx, "Este mes", legendX, 54, legendWidth, 14, 11, "#A5A9B6", false, "left");
    return ctx.getImage();
  }

  const compact = entries.length === 4;
  const rowHeight = compact ? 24 : 30;
  const blockHeight = rowHeight * entries.length;
  const top = (height - blockHeight) / 2;
  const valueWidth = Math.min(86, Math.round(legendWidth * 0.48));
  const valueX = width - valueWidth;
  const nameX = legendX + 13;
  const nameWidth = valueX - nameX - 5;
  const nameSize = nameWidth < 70 ? 11 : compact ? 12 : 13;
  const pctSize = compact ? 10 : 11;

  entries.forEach((entry, i) => {
    const y = top + rowHeight * i;
    const color = RING_COLORS[i % RING_COLORS.length];

    const marker = new Path();
    marker.addRoundedRect(new Rect(legendX, y + 4, 5, compact ? 16 : 20), 2.5, 2.5);
    ctx.addPath(marker);
    ctx.setFillColor(new Color(color));
    ctx.fillPath();

    canvasLabel(ctx, fitCategoryName(entry.name, nameWidth, nameSize),
      nameX, y, nameWidth, 16, nameSize, "#E4E6EB", true, "left");

    const pct = (entry.cents / total * 100).toFixed(1).replace(".", ",") + " %";
    canvasLabel(ctx, pct, nameX, y + (compact ? 12 : 15),
      nameWidth, compact ? 12 : 14, pctSize, "#A5A9B6", false, "left");

    const value = money(entry.cents) + " €";
    const valueSize = Math.max(8, Math.min(compact ? 13 : 14,
      (valueWidth - 2) / (value.length * 0.57)));

    canvasLabel(ctx, value, valueX, y + 3, valueWidth, 20,
      valueSize, "#FFFFFF", true, "right");
  });

  return ctx.getImage();
}

function makeCircleCategoryWidget(data, stale) {
  if (!Array.isArray(data.categories)) {
    throw new Error("No hay datos de Categoría. Revisa la propiedad o actualiza el widget.");
  }

  if (config.widgetFamily === "small" || data.categories.some(c => c.cents < 0)) {
    return makeCategoryWidget(data, stale);
  }

  const current = data.months[2];
  const entries = categoryRows(data.categories, 4);
  const sum = entries.reduce((acc, c) => acc + c.cents, 0);
  const w = baseWidget("CATEGORÍAS · " + current.short, stale);
  const width = contentWidth(false);

  w.addSpacer();
  const body = w.addImage(donutChart(entries, sum, Math.round(width * 100 / 82)));
  body.imageSize = new Size(width, 82);

  addFooter(w, data, stale, 11);
  return w;
}

function renderDesign(data, settings, stale = false) {
  if (settings.design === "presupuesto") {
    return makeBudgetWidget(data, settings.budget, stale);
  }
  if (settings.design === "categorias") {
    return makeCategoryWidget(data, stale);
  }
  if (settings.design === "categorias-circulo") {
    return makeCircleCategoryWidget(data, stale);
  }
  return makeWidget(data, stale);
}

function errorWidget(message) {
  const w = new ListWidget();
  w.backgroundColor = new Color("#17191E");
  w.setPadding(14,14,14,14);
  w.refreshAfterDate = new Date(Date.now() + 10 * 60000);
  addHeader(w);
  w.addSpacer();
  const t = w.addText(message);
  t.textColor = new Color("#E3C16E");
  t.font = Font.mediumSystemFont(13);
  t.lineLimit = 4;
  w.addSpacer();
  return w;
}

function databaseId(link) {
  const value = String(link || "").trim().split(/[?#]/)[0].replace(/\/+$/, "");
  const part = value.split("/").pop();
  const match = part.match(/(?:^|-)([a-f0-9]{32}|[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12})$/i);
  if (!match) throw Error("Pega el enlace de Gastos abierta como página completa.");
  const hex = match[1].replace(/-/g,"").toLowerCase();
  return hex.replace(/^(.{8})(.{4})(.{4})(.{4})(.{12})$/, "$1-$2-$3-$4-$5");
}

function removeKey(key) {
  if (Keychain.contains(key)) Keychain.remove(key);
}

async function choose(title, items, message = "") {
  const a = new Alert();
  a.title = title;
  if (message) a.message = message;
  items.forEach(item => a.addAction(item));
  a.addCancelAction("Cancelar");
  return await a.presentSheet();
}

async function setup() {
  const mode = await choose("Conectar Gastos", ["Importar desde Archivos","Introducir datos a mano"],
    "Selecciona tu GastosIngresos-Config.json de iCloud Drive → Shortcuts o usa el token y el enlace de Gastos.");
  if (mode < 0) return null;
  let link, token, sourceId;
  if (mode === 0) {
    let paths;
    try { paths = await DocumentPicker.open(["public.json","public.text"]); }
    catch (_) { throw Error("No se abrió el archivo. Vuelve a intentarlo o usa la conexión manual."); }
    if (!paths || !paths.length) return null;
    try {
      const file = JSON.parse(FileManager.local().readString(paths[0]).replace(/^\uFEFF/,""));
      link = file.IDGastos;
      if (file.DataSourceGastos) {
        try { sourceId = databaseId(file.DataSourceGastos); } catch (_) {}
      }
      token = file.NotionToken;
      if (!link || !token) throw Error();
    } catch (_) {
      throw Error("Elige GastosIngresos-Config.json del atajo. Descárgalo en Archivos si está en la nube.");
    }
  } else {
    const a = new Alert();
    a.title = "Tu tabla de Gastos";
    a.message = "Abre Gastos en tu copia de Notion y copia su enlace.";
    a.addSecureTextField("Token de Notion","");
    a.addTextField("Enlace de Gastos","");
    a.addAction("Validar");
    a.addCancelAction("Cancelar");
    if (await a.presentAlert() < 0) return null;
    token = a.textFieldValue(0);
    link = a.textFieldValue(1);
  }
  if (typeof token !== "string" || !token.trim() || /\s/.test(token.trim()))
    throw Error("Revisa el token.");
  return {db:databaseId(link),sourceId,token:token.trim(),budget:0};
}

async function budgetInput(previous) {
  const a = new Alert();
  a.title = "Presupuesto mensual (€)";
  a.message = "Por ejemplo, 300 o 450,50. Sin separador de miles.";
  a.addTextField("Importe",previous ? (previous/100).toFixed(2).replace(".",",") : "");
  a.addAction("Guardar");
  a.addCancelAction("Cancelar");
  if (await a.presentAlert() < 0) return null;
  return readSettings("presupuesto:" + a.textFieldValue(0).trim()).budget;
}

async function run() {
  let profile = Keychain.contains(KEY) ? JSON.parse(Keychain.get(KEY)) : null;
  let fresh = false;
  const parameter = String(args.widgetParameter ?? "").trim();
  let option = parameter || profile?.defaultView || "resumen";
  let saveView = false;
  if (config.runsInApp && profile) {
    const action = await choose("Widget Gastos",["Resumen","Presupuesto","Categorías · barras",
      "Categorías · círculo","Cambiar presupuesto","Reconfigurar Notion","Desconectar"],
      "El diseño elegido se guardará para los widgets que tengan el parámetro vacío.");
    if (action < 0) return;
    if (action === 6) {
      if (await choose("¿Borrar la conexión y los totales de este script?",["Desconectar"],
          "Se conservan el archivo del atajo y los registros de Notion.") === 0) {
        removeKey(KEY);
        removeKey(CACHE_KEY);
      }
      return;
    }
    saveView = action >= 0 && action <= 3;
    if (action === 5) profile = null;
    option = ["resumen","presupuesto","categorias","categorias:circulo","presupuesto","resumen"][action];
    if (action === 4 || (action === 1 && !profile.budget)) {
      const budget = await budgetInput(profile.budget);
      if (!budget) return;
      profile.budget = budget;
      Keychain.set(KEY,JSON.stringify(profile));
    }
  }
  if (!profile) {
    if (!config.runsInApp) throw Error("Abre el script en Scriptable para conectar Notion.");
    profile = await setup();
    if (!profile) return;
    fresh = true;
    option = "resumen";
  }
  DB = databaseId(profile.db);
  NOTION_URL = "https://app.notion.com/p/" + DB.replace(/-/g,"");
  const settings = readSettings(option, profile.budget);
  const now = new Date();
  let data, stale = false;
  try {
    data = await getTotals(profile.token, now, profile.sourceId);
  } catch (e) {
    if (!fresh && (e.status === 0 || e.status === 429 || e.status >= 500) && Keychain.contains(CACHE_KEY)) {
      try {
        const saved = JSON.parse(Keychain.get(CACHE_KEY));
        if (databaseId(saved.db) === DB && saved.data.months[2].key === monthKey(now)) {
          data = saved.data;
          stale = true;
        }
      } catch (_) {}
    }
    if (!data) throw e;
  }
  if (fresh) {
    const answer = await choose("¿Guardar esta conexión?",["Guardar","Guardar y fijar presupuesto"],
      "Fuente seleccionada: " + data.sourceName + ". Comprueba que sea Gastos. Scriptable guardará el token en el llavero.");
    if (answer < 0) return;
    if (answer === 1) {
      const budget = await budgetInput(0);
      if (budget) profile.budget = budget;
    }
    profile.sourceId = data.sourceId;
    removeKey(CACHE_KEY);
    Keychain.set(KEY,JSON.stringify(profile));
  }
  if (!stale) Keychain.set(CACHE_KEY,JSON.stringify({db:DB,data}));
  const widget = renderDesign(data,settings,stale);
  if (saveView && profile.defaultView !== option) {
    profile.defaultView = option;
    Keychain.set(KEY, JSON.stringify(profile));
  }
  return widget;
}

async function main() {
  let widget;
  try { widget = await run(); }
  catch (e) {
    const message = e.message || "Revisa la conexión con Notion.";
    if (config.runsInApp) {
      const alert = new Alert();
      alert.title = "Widget Gastos";
      alert.message = message;
      alert.addAction("Cerrar");
      await alert.presentAlert();
    } else widget = errorWidget(message);
  }
  if (widget) {
    Script.setWidget(widget);
    if (config.runsInApp) await widget.presentMedium();
  }
  Script.complete();
}

await main();
