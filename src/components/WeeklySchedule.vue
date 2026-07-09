<template>
  <div class="no-print actions-bar">
    <button class="print-btn" @click="printPlanner">
      <svg
        width="14"
        height="14"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path
          d="M6 9V2h12v7M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"
        />
        <path d="M6 14h12v8H6z" />
      </svg>
      Print / Save PDF
    </button>
    <button class="edit-btn" @click="openEditModal">
      <svg
        width="14"
        height="14"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7" />
        <path d="M18.5 2.5a2.121 2.121 0 1 1 3 3L12 15l-4 1 1-4z" />
      </svg>
      Edit Planner
    </button>
  </div>

  <dialog ref="editModal" id="edit-modal" class="no-print edit-modal">
    <div class="modal-header">
      <span class="modal-title">Edit Planner Settings</span>
      <button class="close-modal-btn" @click="closeEditModal">
        <svg
          width="18"
          height="18"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <line x1="18" y1="6" x2="6" y2="18"></line>
          <line x1="6" y1="6" x2="18" y2="18"></line>
        </svg>
      </button>
    </div>
    <form class="modal-form" @submit.prevent="savePlannerSettings">
      <div class="modal-scroll-area">
        <div class="form-group">
          <label for="input-term">Term Number / Name</label>
          <input
            ref="inputTerm"
            type="text"
            id="input-term"
            required
            placeholder="e.g. Summer or 242"
          />
        </div>
        <div class="form-group">
          <label for="input-year">Year Label</label>
          <input
            ref="inputYear"
            type="text"
            id="input-year"
            required
            placeholder="e.g. 2025-2026 (1447-1448H)"
          />
        </div>
        <div class="form-group">
          <label for="input-start">Range Start (Classes Begin)</label>
          <input ref="inputStart" type="date" id="input-start" required />
        </div>
        <div class="form-group">
          <label for="input-end">Range End (Planner End)</label>
          <input ref="inputEnd" type="date" id="input-end" required />
        </div>
        <div class="form-group">
          <label for="input-colors">Colors Mapping (JSON)</label>
          <textarea
            ref="inputColors"
            id="input-colors"
            required
            rows="4"
            placeholder="Colors JSON mapping"
          ></textarea>
        </div>
        <div class="form-group">
          <label for="input-highlights">Highlights (JSON Array)</label>
          <textarea
            ref="inputHighlights"
            id="input-highlights"
            required
            rows="5"
            placeholder="Highlights JSON array"
          ></textarea>
        </div>
        <div class="form-group">
          <label for="input-comments">Comments (JSON Array)</label>
          <textarea
            ref="inputComments"
            id="input-comments"
            required
            rows="5"
            placeholder="Comments JSON array"
          ></textarea>
        </div>
        <div class="form-group">
          <label for="input-legend">Legend (JSON Array)</label>
          <textarea
            ref="inputLegend"
            id="input-legend"
            required
            rows="4"
            placeholder="Legend JSON array"
          ></textarea>
        </div>
      </div>
      <div class="modal-actions">
        <button type="button" class="modal-btn btn-secondary" @click="closeEditModal">
          Cancel
        </button>
        <button type="submit" class="modal-btn btn-primary">Save Changes</button>
      </div>
    </form>
  </dialog>

  <div class="page" id="planner-page">
    <div ref="plannerHeader" class="header" id="planner-header"></div>
    <hr class="divider" />
    <div class="cal-wrap">
      <table class="cal" id="planner-table">
        <colgroup ref="calCols" id="cal-cols"></colgroup>
        <thead ref="calHead" id="cal-head"></thead>
        <tbody ref="calBody" id="cal-body"></tbody>
      </table>
    </div>
    <div ref="plannerLegend" class="legend" id="planner-legend"></div>
  </div>
</template>
<script setup lang="ts">
import { onMounted, ref } from "vue";

/* ═══════════════════════════════════════════════════════════════════
   ▌ DYNAMIC VARIABLES — edit these to customise the planner
   ═══════════════════════════════════════════════════════════════════ */

let TERM_NUMBER = "Summer";
let YEAR = "2025-2026 (1447-1448H)";
let RANGE_START = new Date(2026, 5, 21); //  June 21, 2026 Classes begin
let RANGE_END = new Date(2026, 7, 30); // August 18, 2026 Final exams

let colors: Record<string, string> = {
  yellow: "#fff9c4",
  green: "#c8e6c9",
  orange: "#ffcc80",
  red: "#ef9a9a",
};

let HIGHLIGHTS = [
  { date: "2026-06-23", color: colors.orange },
  { date: "2026-07-23", color: colors.orange },
  { date: "2026-08-13", color: colors.orange },
  { date: "2026-08-16", color: colors.green },
  { date: "2026-08-17", color: colors.green },
  { date: "2026-08-18", color: colors.green },
  { date: "2026-08-30", color: colors.yellow },
];

let COMMENTS = [
  { date: "2026-06-21", text: "Classes begin" },
  {
    date: "2026-06-23",
    text: "Last day for late registration* and Add/Drop (Drop without charge)",
  },
  { date: "2026-07-23", text: 'Last day for withdrawing courses with grade of "W"' },
  { date: "2026-08-13", text: 'Last day for withdrawing courses with grade of "WP/WF"' },
  { date: "2026-08-13", text: "Last Day for Changing Major" },
  { date: "2026-08-16", text: "Final Exams begin" },
  { date: "2026-08-18", text: "Final Exams end" },
  { date: "2026-08-19", text: "Deadline for submitting grades to the Registrar's office" },
  { date: "2026-08-30", text: "Fall Semester 2026/2027 begins" },
];

let LEGEND = [
  { color: colors.yellow, label: "Important academic date" },
  { color: colors.orange, label: "Important dates" },
  { color: colors.green, label: "Final examinations" },
];

/* ═══════════════════════════════════════════════════════════════════
   ▌ RENDERING ENGINE — no need to edit below this line
   ═══════════════════════════════════════════════════════════════════ */

// Reversed order so SUN sits on the far right of the LTR table
const DAYS = [
  { en: "SAT", ar: "السبت" },
  { en: "FRI", ar: "الجمعة" },
  { en: "THU", ar: "الخميس" },
  { en: "WED", ar: "الأربعاء" },
  { en: "TUE", ar: "الثلاثاء" },
  { en: "MON", ar: "الاثنين" },
  { en: "SUN", ar: "الأحد" },
];

const MONTHS_EN = [
  "Jan",
  "Feb",
  "Mar",
  "Apr",
  "May",
  "Jun",
  "Jul",
  "Aug",
  "Sep",
  "Oct",
  "Nov",
  "Dec",
];

const MONTHS_HIJRI = [
  "محرم",
  "صفر",
  "ربيع الأول",
  "ربيع الآخر",
  "جمادى الأولى",
  "جمادى الآخرة",
  "رجب",
  "شعبان",
  "رمضان",
  "شوال",
  "ذو القعدة",
  "ذو الحجة",
];

const plannerHeader = ref<HTMLElement | null>(null);
const calCols = ref<HTMLElement | null>(null);
const calHead = ref<HTMLElement | null>(null);
const calBody = ref<HTMLElement | null>(null);
const plannerLegend = ref<HTMLElement | null>(null);
const editModal = ref<HTMLDialogElement | null>(null);
const inputTerm = ref<HTMLInputElement | null>(null);
const inputYear = ref<HTMLInputElement | null>(null);
const inputStart = ref<HTMLInputElement | null>(null);
const inputEnd = ref<HTMLInputElement | null>(null);
const inputColors = ref<HTMLTextAreaElement | null>(null);
const inputHighlights = ref<HTMLTextAreaElement | null>(null);
const inputComments = ref<HTMLTextAreaElement | null>(null);
const inputLegend = ref<HTMLTextAreaElement | null>(null);

const dateKey = (d: Date) =>
  d.getFullYear() +
  "-" +
  String(d.getMonth() + 1).padStart(2, "0") +
  "-" +
  String(d.getDate()).padStart(2, "0");

const addDays = (d: Date, n: number) => {
  const r = new Date(d);
  r.setDate(r.getDate() + n);
  return r;
};

const fmtDate = (d: Date) => MONTHS_EN[d.getMonth()] + " " + d.getDate() + ", " + d.getFullYear();

let highlightMap: Record<string, string> = {};
let commentMap: Record<string, string[]> = {};
function buildLookupMaps() {
  highlightMap = Object.fromEntries(HIGHLIGHTS.map((h) => [h.date, h.color]));
  commentMap = {};
  COMMENTS.forEach((c) => {
    (commentMap[c.date] = commentMap[c.date] || []).push(c.text);
  });
}
buildLookupMaps();

/* ── Hijri converter (Kuwaiti algorithm) ─────────────────────────── */
function toHijri(y, m, d) {
  if (m < 3) {
    y--;
    m += 12;
  }
  const A = Math.floor(y / 100);
  const B = 2 - A + Math.floor(A / 4);
  const jd = Math.floor(365.25 * (y + 4716)) + Math.floor(30.6001 * (m + 1)) + d + B - 1524 + 0.5;
  const z = jd - 1948439.5;
  const a = Math.floor((z - 0.25) / 10631);
  const b = z - 0.25 - 10631 * a;
  const c = Math.floor((b + 0.5) / 354.36667);
  const dd = Math.floor(b + 0.5 - 354.36667 * c) + 1;
  const j = Math.floor((dd - 0.5) / 29.5) + 1;
  return {
    d: Math.ceil(dd - 29.5 * Math.floor((dd - 0.5) / 29.5)),
    m: j <= 12 ? j : j - 12,
    y: 30 * a + c + (j <= 12 ? 0 : 1),
  };
}

/* ── Build week array ────────────────────────────────────────────── */
function getWeeks() {
  const startSun = new Date(RANGE_START);
  startSun.setDate(startSun.getDate() - startSun.getDay());
  const weeks: Date[][] = [];
  let cur = new Date(startSun);
  while (cur <= RANGE_END) {
    const week = Array.from({ length: 7 }, () => {
      const d = new Date(cur);
      cur = addDays(cur, 1);
      return d;
    });
    weeks.push(week);
  }
  return weeks;
}

function renderHeader() {
  if (!plannerHeader.value) return;
  plannerHeader.value.innerHTML = `
    <div class="header-left">
      <span class="title-main"><strong>${TERM_NUMBER}</strong></span>
      <span class="title-sub">Academic Term &nbsp;${TERM_NUMBER}</span>
      <span class="title-en">Weekly planner for the semester</span>
    </div>
    <div class="header-center">${YEAR}</div>
    <div class="header-right">
      <span class="org-name">College of Computer Engineering & Sciences</span>
      Prepared by Abdulhamid Alabbad<br>
      <span class="date-range">${fmtDate(RANGE_START)} &ndash; ${fmtDate(RANGE_END)}</span>
    </div>`;
}

function renderCols() {
  if (!calCols.value) return;
  let html = "";
  for (let i = 0; i < 7; i++) html += `<col style="width:auto">`;
  html += `<col style="width:20mm">`;
  calCols.value.innerHTML = html;
}

function renderHead() {
  if (!calHead.value) return;
  let html = "<tr>";
  DAYS.forEach((d) => {
    html += `<th><span class="day-inline">${d.en} &nbsp; ${d.ar}</span></th>`;
  });
  html += `<th class="weeks-header">WEEKS</th></tr>`;
  calHead.value.innerHTML = html;
}

function renderBody() {
  if (!calBody.value) return;
  const weeks = getWeeks();
  let weekNum = 1;
  let html = "";

  weeks.forEach((days) => {
    const inRange = days.some((d) => d >= RANGE_START && d <= RANGE_END);
    const monthLabel = MONTHS_EN[days[3].getMonth()];

    html += "<tr>";

    // Reverse the generated week to match the visual SAT...SUN order
    const visualDays = [...days].reverse();

    visualDays.forEach((day) => {
      const key = dateKey(day);
      const outside = day < RANGE_START || day > RANGE_END;
      const bg = !outside && highlightMap[key] ? highlightMap[key] : "";
      const comments = !outside && commentMap[key] ? commentMap[key] : [];
      const h = toHijri(day.getFullYear(), day.getMonth() + 1, day.getDate());

      html += `<td${outside ? ' class="outside"' : ""}${bg ? ` style="background:${bg}"` : ""}>`;
      html += `<span class="greg">${day.getDate()}</span>`;
      comments.forEach((c) => {
        html += `<span class="comment">${c.replace(/\n/g, "<br>")}</span>`;
      });
      html += `<span class="hijri">${h.d}/${h.m}</span>`;
      html += `</td>`;
    });

    // WEEKS cell
    html += `<td class="weeks-cell">`;
    if (inRange) {
      const midDay = days[3];
      const hMid = toHijri(midDay.getFullYear(), midDay.getMonth() + 1, midDay.getDate());
      const hijriMonthLabel = MONTHS_HIJRI[hMid.m - 1];

      html += `<div class="week-cell-content">`;
      html += `  <div class="week-num-flex">${String(weekNum).padStart(2, "0")}</div>`;
      html += `  <div class="week-month-flex">`;
      html += `    <span>${monthLabel}</span>`;
      html += `    <span>${hijriMonthLabel}</span>`;
      html += `  </div>`;
      html += `</div>`;
    }
    html += `</td></tr>`;

    if (inRange) weekNum++;
  });

  calBody.value.innerHTML = html;
}

function renderLegend() {
  if (!plannerLegend.value) return;
  let html = LEGEND.map(
    (item) => `
    <div class="legend-item">
      <div class="legend-swatch" style="background:${item.color}"></div>
      <span>${item.label}</span>
    </div>`,
  ).join("");
  html += `<span class="note">Dates may change — verify at the official registrar portal.</span>`;
  plannerLegend.value.innerHTML = html;
}

const dateToISOString = (d: Date) => {
  const yyyy = d.getFullYear();
  const mm = String(d.getMonth() + 1).padStart(2, "0");
  const dd = String(d.getDate()).padStart(2, "0");
  return `${yyyy}-${mm}-${dd}`;
};

function printPlanner() {
  window.print();
}

function openEditModal() {
  if (inputTerm.value) inputTerm.value.value = TERM_NUMBER;
  if (inputYear.value) inputYear.value.value = YEAR;
  if (inputStart.value) inputStart.value.value = dateToISOString(RANGE_START);
  if (inputEnd.value) inputEnd.value.value = dateToISOString(RANGE_END);

  if (inputColors.value) inputColors.value.value = JSON.stringify(colors, null, 2);

  const mappedHighlights = HIGHLIGHTS.map((h) => {
    const name = Object.keys(colors).find((k) => colors[k] === h.color) || h.color;
    return { date: h.date, color: name };
  });
  if (inputHighlights.value)
    inputHighlights.value.value = JSON.stringify(mappedHighlights, null, 2);

  if (inputComments.value) inputComments.value.value = JSON.stringify(COMMENTS, null, 2);

  const mappedLegend = LEGEND.map((l) => {
    const name = Object.keys(colors).find((k) => colors[k] === l.color) || l.color;
    return { color: name, label: l.label };
  });
  if (inputLegend.value) inputLegend.value.value = JSON.stringify(mappedLegend, null, 2);

  editModal.value?.showModal();
}

function closeEditModal() {
  editModal.value?.close();
}

function savePlannerSettings(event: Event) {
  event.preventDefault();

  try {
    const parsedColors = JSON.parse(inputColors.value?.value ?? "{}");
    const parsedHighlights = JSON.parse(inputHighlights.value?.value ?? "[]");
    const parsedComments = JSON.parse(inputComments.value?.value ?? "[]");
    const parsedLegend = JSON.parse(inputLegend.value?.value ?? "[]");

    if (typeof parsedColors !== "object" || parsedColors === null) {
      throw new Error("Colors must be a JSON object");
    }
    if (!Array.isArray(parsedHighlights)) throw new Error("Highlights must be a JSON array");
    if (!Array.isArray(parsedComments)) throw new Error("Comments must be a JSON array");
    if (!Array.isArray(parsedLegend)) throw new Error("Legend must be a JSON array");

    colors = parsedColors;

    HIGHLIGHTS = parsedHighlights.map((h: { date: string; color: string }) => ({
      date: h.date,
      color: colors[h.color] || h.color,
    }));

    COMMENTS = parsedComments;

    LEGEND = parsedLegend.map((l: { color: string; label: string }) => ({
      color: colors[l.color] || l.color,
      label: l.label,
    }));

    TERM_NUMBER = inputTerm.value?.value ?? TERM_NUMBER;
    YEAR = inputYear.value?.value ?? YEAR;

    const startVal = inputStart.value?.value ?? "";
    const endVal = inputEnd.value?.value ?? "";

    const [startY, startM, startD] = startVal.split("-").map(Number);
    const [endY, endM, endD] = endVal.split("-").map(Number);

    RANGE_START = new Date(startY, startM - 1, startD);
    RANGE_END = new Date(endY, endM - 1, endD);

    buildLookupMaps();
    renderAll();
    closeEditModal();
  } catch (err) {
    const message = err instanceof Error ? err.message : String(err);
    alert("Invalid JSON or settings format:\n" + message);
  }
}

function renderAll() {
  renderHeader();
  renderCols();
  renderHead();
  renderBody();
  renderLegend();
}

onMounted(() => {
  renderAll();
});
</script>
<style>
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Outfit:wght@400;500;600;700;800;900&display=swap");

/* ── Reset ─────────────────────────────────────────────────── */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: "Inter", sans-serif;
  background: radial-gradient(circle at top left, #f1f5f9, #e2e8f0);
  min-height: 100vh;
  padding-bottom: 20px;
}

/* ── Action Bar ────────────────────────────────────────────── */
.actions-bar {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 15px auto 5px auto;
  max-width: 210mm;
  width: 100%;
}
.print-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: #4f46e5;
  color: #fff;
  border: none;
  padding: 8px 16px;
  font-family: "Outfit", sans-serif;
  font-size: 9.5pt;
  font-weight: 600;
  border-radius: 6px;
  cursor: pointer;
  box-shadow:
    0 4px 6px -1px rgba(79, 70, 229, 0.2),
    0 2px 4px -1px rgba(79, 70, 229, 0.1);
  transition: all 0.2s ease;
}
.print-btn:hover {
  background: #4338ca;
  transform: translateY(-1px);
  box-shadow: 0 10px 15px -3px rgba(79, 70, 229, 0.3);
}
.print-btn:active {
  transform: translateY(0);
}
.edit-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: #475569;
  color: #fff;
  border: none;
  padding: 8px 16px;
  font-family: "Outfit", sans-serif;
  font-size: 9.5pt;
  font-weight: 600;
  border-radius: 6px;
  cursor: pointer;
  box-shadow:
    0 4px 6px -1px rgba(71, 85, 105, 0.2),
    0 2px 4px -1px rgba(71, 85, 105, 0.1);
  transition: all 0.2s ease;
}
.edit-btn:hover {
  background: #334155;
  transform: translateY(-1px);
  box-shadow: 0 10px 15px -3px rgba(71, 85, 105, 0.3);
}
.edit-btn:active {
  transform: translateY(0);
}

/* ── A4 page shell ─────────────────────────────────────────── */
.page {
  width: 210mm;
  height: 297mm;
  margin: 10mm auto;
  padding: 5mm 5mm 3mm 5mm;
  background: #fff;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow:
    0 10px 25px -5px rgba(0, 0, 0, 0.1),
    0 8px 10px -6px rgba(0, 0, 0, 0.1);
  border-radius: 4px;
}

/* ── Header ────────────────────────────────────────────────── */
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 2mm;
  gap: 4px;
  flex-shrink: 0;
}

.header-left {
  display: flex;
  flex-direction: column;
  line-height: 1.3;
}

.header-left .title-main {
  font-family: "Outfit", sans-serif;
  font-size: 15pt;
  font-weight: 800;
  color: #0f172a;
  letter-spacing: -0.3px;
}

.header-left .title-main strong {
  font-size: 17pt;
  color: #4f46e5;
  font-weight: 900;
}

.header-left .title-sub {
  font-family: "Inter", sans-serif;
  font-size: 8pt;
  font-weight: 600;
  color: #475569;
  margin-top: 1px;
}

.header-left .title-en {
  font-family: "Inter", sans-serif;
  font-size: 7pt;
  color: #64748b;
  font-style: normal;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-top: 1px;
}

.header-center {
  font-family: "Outfit", sans-serif;
  font-size: 20pt;
  font-weight: 900;
  color: #f1f5f9;
  line-height: 1;
  user-select: none;
  background: linear-gradient(180deg, #e2e8f0 0%, #cbd5e1 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  opacity: 0.8;
  position: relative;
  flex-shrink: 0;
}

.header-right {
  font-family: "Inter", sans-serif;
  text-align: right;
  font-size: 7.5pt;
  color: #475569;
  line-height: 1.4;
}

.header-right .org-name {
  font-family: "Outfit", sans-serif;
  font-weight: 700;
  font-size: 9pt;
  color: #0f172a;
  letter-spacing: -0.1px;
  margin-bottom: 1px;
  display: block;
}

.header-right .date-range {
  font-family: "Outfit", sans-serif;
  font-size: 7pt;
  color: #4f46e5;
  font-weight: 600;
  background: #e0e7ff;
  padding: 2px 6px;
  border-radius: 4px;
  display: inline-block;
  margin-top: 3px;
}

/* ── Divider ───────────────────────────────────────────────── */
.divider {
  border: none;
  height: 1px;
  background: linear-gradient(90deg, #e2e8f0 0%, #cbd5e1 50%, #e2e8f0 100%);
  margin-bottom: 2mm;
  flex-shrink: 0;
}

/* ── Calendar table ────────────────────────────────────────── */
.cal-wrap {
  flex: 1;
  overflow: hidden;
}

table.cal {
  width: 100%;
  height: 100%;
  /* border-collapse: collapse; */
  table-layout: fixed;
}

/* ── Header row ────────────────────────────────────────────── */
table.cal thead th {
  background: #0f172a;
  color: #ffffff;
  text-align: center;
  font-family: "Outfit", sans-serif;
  font-weight: 700;
  font-size: 7.5pt;
  padding: 6px 4px;
  border: 1px solid #1e293b;
  line-height: 1.2;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

table.cal thead th.weeks-header {
  background: #4f46e5;
  border: 1px solid #4338ca;
  font-size: 7.5pt;
  letter-spacing: 1px;
}

table.cal thead th .day-inline {
  font-size: 7.5pt;
  display: inline-block;
}

/* ── Body cells ────────────────────────────────────────────── */
table.cal tbody tr {
  height: 12mm;
}
table.cal tbody td {
  border: 1px solid #e2e8f0;
  vertical-align: top;
  padding: 2.5px 3px 2px 3px;
  position: relative;
  background: #fff;
  overflow: hidden;
}

/* Gregorian day number — top-left */
.greg {
  font-family: "Outfit", sans-serif;
  font-size: 8.5pt;
  font-weight: 700;
  color: #1e293b;
  line-height: 1;
  display: block;
}

/* Hijri date — bottom-right */
.hijri {
  position: absolute;
  bottom: 2px;
  right: 3px;
  font-family: "Outfit", sans-serif;
  font-size: 6pt;
  font-weight: 500;
  color: #94a3b8;
}

/* Event comment text */
.comment {
  display: block;
  font-size: 5.5pt;
  color: #334155;
  line-height: 1.25;
  margin-top: 3px;
  padding: 1.5px 4px;
  background: rgba(241, 245, 249, 0.85);
  border-left: 2px solid #6366f1;
  border-radius: 2px;
  word-break: break-word;
  font-family: "Inter", sans-serif;
  font-weight: 500;
}

td[style*="background"] .comment {
  background: rgba(255, 255, 255, 0.45);
  border-left-color: rgba(0, 0, 0, 0.25);
  color: #0f172a;
}

/* Outside date-range cells */
td.outside {
  background: #f8fafc !important;
}
td.outside .greg {
  color: #cbd5e1;
}
td.outside .hijri {
  color: #cbd5e1;
}

/* ── WEEKS column ──────────────────────────────────────────── */
table.cal tbody td.weeks-cell {
  background: #1e1b4b;
  color: #ffffff;
  text-align: center;
  vertical-align: middle;
  border: 1px solid #312e81;
  padding: 3px;
}

.week-cell-content {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
  gap: 3px;
  height: 100%;
}

.week-num-flex {
  font-family: "Outfit", sans-serif;
  font-size: 15pt;
  font-weight: 800;
  line-height: 1;
  color: #ffffff;
}

.week-month-flex {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 2px;
  font-family: "Outfit", sans-serif;
  font-size: 6.5pt;
  font-weight: 700;
  letter-spacing: 0.5px;
  border-left: 1px solid rgba(255, 255, 255, 0.25);
  width: 100%;
  height: 100%;
  text-align: center;
  line-height: 1.1;
  text-transform: uppercase;
  color: #a5b4fc;
}

/* ── Legend ────────────────────────────────────────────────── */
.legend {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 3mm;
  padding: 6px 12px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  flex-shrink: 0;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-family: "Inter", sans-serif;
  font-size: 7pt;
  color: #475569;
  font-weight: 500;
}

.legend-swatch {
  width: 10px;
  height: 10px;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 3px;
  flex-shrink: 0;
}

.note {
  font-family: "Inter", sans-serif;
  font-size: 6.5pt;
  color: #64748b;
  margin-left: auto;
  font-style: italic;
  font-weight: 400;
}

/* ── Edit Modal ────────────────────────────────────────────── */
dialog.edit-modal {
  border: none;
  border-radius: 12px;
  padding: 24px;
  width: 95%;
  max-width: 600px;
  background: #ffffff;
  box-shadow:
    0 20px 25px -5px rgba(0, 0, 0, 0.1),
    0 10px 10px -5px rgba(0, 0, 0, 0.04);
  margin: auto;
  font-family: "Inter", sans-serif;
}
dialog.edit-modal::backdrop {
  background: rgba(15, 23, 42, 0.3);
  backdrop-filter: blur(4px);
}
.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.modal-title {
  font-family: "Outfit", sans-serif;
  font-size: 14pt;
  font-weight: 700;
  color: #0f172a;
}
.close-modal-btn {
  background: transparent;
  border: none;
  color: #94a3b8;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  transition: background-color 0.2s;
}
.close-modal-btn:hover {
  background-color: #f1f5f9;
  color: #475569;
}
.modal-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.modal-scroll-area {
  max-height: 60vh;
  overflow-y: auto;
  padding-right: 12px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.modal-scroll-area::-webkit-scrollbar {
  width: 6px;
}
.modal-scroll-area::-webkit-scrollbar-track {
  background: #f1f5f9;
  border-radius: 3px;
}
.modal-scroll-area::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 3px;
}
.modal-scroll-area::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}
.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.form-group label {
  font-size: 9pt;
  font-weight: 600;
  color: #475569;
  text-align: left;
}
.form-group input,
.form-group textarea {
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 9.5pt;
  font-family: "Inter", sans-serif;
  color: #0f172a;
  transition:
    border-color 0.2s,
    box-shadow 0.2s;
}
.form-group textarea {
  font-family: "Courier New", Courier, monospace;
  font-size: 8.5pt;
  resize: vertical;
  min-height: 100px;
  background: #f8fafc;
}
.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #4f46e5;
  box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.15);
  background: #fff;
}
.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 10px;
}
.modal-btn {
  padding: 10px 20px;
  font-family: "Outfit", sans-serif;
  font-size: 10pt;
  font-weight: 600;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
}
.btn-secondary {
  background: #f1f5f9;
  color: #475569;
  border: 1px solid #e2e8f0;
}
.btn-secondary:hover {
  background: #e2e8f0;
}
.btn-primary {
  background: #4f46e5;
  color: #fff;
  border: none;
  box-shadow: 0 4px 6px -1px rgba(79, 70, 229, 0.2);
}
.btn-primary:hover {
  background: #4338ca;
}

/* ── Print ─────────────────────────────────────────────────── */
@page {
  size: A4 portrait;
  margin: 0;
}

@media print {
  body {
    background: #fff;
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
  }
  .page {
    width: 210mm;
    height: 297mm;
    margin: 0;
    padding: 5mm 5mm 3mm 5mm;
    box-shadow: none;
    border: none;
    border-radius: 0;
  }
  .no-print {
    display: none !important;
  }
}
</style>
