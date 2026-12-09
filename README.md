# operation-4-planner
Interactive 168-hour weekly schedule and 4.0 GPA pacing planner for working or busy students.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>168-HOUR STUDIO // 4.0 GPA PACING PLANNER</title>
  <meta name="theme-color" content="#0b0f19" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <link rel="manifest" href="./manifest.json" />
  <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='112' fill='%230b0f19'/%3E%3Crect x='24' y='24' width='464' height='464' rx='92' fill='none' stroke='%2338bdf8' stroke-width='16'/%3E%3Ctext x='50%25' y='56%25' dominant-baseline='middle' text-anchor='middle' font-family='monospace' font-weight='800' font-size='180' fill='%2338bdf8'%3E4.0%3C/text%3E%3C/svg%3E" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');
    body {
      background-color: #0b0f19;
      color: #f1f5f9;
      font-family: 'Plus Jakarta Sans', sans-serif;
    }
    .font-mono-hud {
      font-family: 'JetBrains Mono', monospace;
    }
    input[type="range"] {
      accent-color: #38bdf8;
    }
    /* Subtle studio dot-matrix background */
    .studio-grid {
      background-image: radial-gradient(rgba(56, 189, 248, 0.12) 1px, transparent 1px);
      background-size: 24px 24px;
    }
    /* Crisp Light Mode Override when Light or System Light Auto is active */
    html.theme-light body {
      background-color: #f8fafc;
      color: #0f172a;
    }
    html.theme-light .studio-grid {
      background-image: radial-gradient(rgba(2, 132, 199, 0.14) 1px, transparent 1px);
    }
    html.theme-light .bg-slate-950,
    html.theme-light .bg-slate-950\/90 {
      background-color: #f1f5f9 !important;
    }
    html.theme-light .bg-slate-900,
    html.theme-light .bg-slate-900\/90,
    html.theme-light .bg-slate-900\/70 {
      background-color: #ffffff !important;
    }
    html.theme-light .bg-slate-800 {
      background-color: #e2e8f0 !important;
    }
    html.theme-light .hover\:bg-slate-800:hover,
    html.theme-light .hover\:bg-slate-700:hover {
      background-color: #cbd5e1 !important;
    }
    html.theme-light .border-slate-800,
    html.theme-light .border-slate-800\/90,
    html.theme-light .border-slate-800\/80,
    html.theme-light .border-slate-700,
    html.theme-light .border-slate-700\/80 {
      border-color: #cbd5e1 !important;
    }
    html.theme-light .text-white {
      color: #0f172a !important;
    }
    html.theme-light .text-slate-100,
    html.theme-light .text-slate-200 {
      color: #1e293b !important;
    }
    html.theme-light .text-slate-300 {
      color: #334155 !important;
    }
    html.theme-light .text-slate-400,
    html.theme-light .text-slate-500 {
      color: #475569 !important;
    }
    html.theme-light .text-sky-300,
    html.theme-light .text-sky-400 {
      color: #0284c7 !important;
    }
    html.theme-light .text-emerald-300,
    html.theme-light .text-emerald-400 {
      color: #059669 !important;
    }
    html.theme-light .text-violet-300,
    html.theme-light .text-violet-400,
    html.theme-light .text-violet-200 {
      color: #6d28d9 !important;
    }
    html.theme-light .text-amber-200,
    html.theme-light .text-amber-300,
    html.theme-light .text-amber-400 {
      color: #b45309 !important;
    }
    html.theme-light .text-teal-200,
    html.theme-light .text-teal-300,
    html.theme-light .text-teal-400 {
      color: #0f766e !important;
    }
    html.theme-light .text-indigo-300,
    html.theme-light .text-indigo-400 {
      color: #4338ca !important;
    }
    html.theme-light .text-rose-200,
    html.theme-light .text-rose-300,
    html.theme-light .text-rose-400 {
      color: #be123c !important;
    }
    html.theme-light .bg-sky-950\/90 {
      background-color: #e0f2fe !important;
    }
    html.theme-light .bg-rose-950\/90 {
      background-color: #ffe4e6 !important;
    }
  </style>
</head>
<body class="studio-grid min-h-screen antialiased selection:bg-sky-500/30 selection:text-sky-200">
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useMemo, useRef } = React;

    const STORAGE_KEY = "studio_168_gpa_planner_v2";
    const ALL_DAYS = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"];
    const DAY_TO_INDEX = { Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6 };
    const DAY_TO_ICS = { Sun: "SU", Mon: "MO", Tue: "TU", Wed: "WE", Thu: "TH", Fri: "FR", Sat: "SA" };

    // Clean default template for public Undergraduate or Graduate/Cert visitors
    const BLANK_TEMPLATE = {
      profileTitle: "MY 4.0 GPA & WORK PLANNER",
      uiTheme: "auto", // "light" | "dark" | "auto"
      degreeLevel: "undergrad", // "undergrad" | "grad"
      shiftMode: "day", // "day" | "night"
      timeFormat: "12h", // "12h" | "24h"
      job1Name: "Primary Job / Shift",
      job1Hours: 15,
      job1Schedule: {
        Mon: { start: "09:00", end: "14:00" },
        Wed: { start: "09:00", end: "14:00" },
        Fri: { start: "09:00", end: "14:00" }
      },
      job2Name: "Secondary / Side Hustle",
      job2Hours: 0,
      job2Schedule: {},
      classSchedule: {
        Tue: { start: "10:00", end: "11:30" },
        Thu: { start: "10:00", end: "11:30" }
      },
      completedCourses: 0,
      totalCourses: 40,
      trackACourses: 2,
      trackBCourses: 4,
      studyHoursPerCourse: 9,
      dailySleepFloor: 7.5,
      termLengthWeeks: 15,
      lifeEvents: [
        { id: "commute", name: "Commute & Meals", weeklyHours: 7 }
      ],
      specificDayEvents: [],
      deadlines: [
        {
          id: "dl_thu",
          title: "Discussion Initial Post",
          day: "Thu",
          time: "23:59",
          notes: "Submit primary response before evening work or activities."
        },
        {
          id: "dl_sun",
          title: "Peer Replies + Weekly Assignments",
          day: "Sun",
          time: "23:59",
          notes: "Complete 2 peer responses and upload all weekly coursework."
        }
      ],
      customDayBlocks: {}
    };

    // Jamal's personal Night-Ops / Grad Preset
    const NIGHT_OPS_PRESET = {
      profileTitle: "JAMAL'S NIGHT-SHIFT 4.0 PLANNER",
      uiTheme: "dark",
      degreeLevel: "grad",
      shiftMode: "night",
      timeFormat: "12h",
      job1Name: "Amazon Sort (M/W/Th/Sat)",
      job1Hours: 20,
      job1Schedule: {
        Mon: { start: "22:30", end: "03:30" },
        Wed: { start: "22:30", end: "03:30" },
        Thu: { start: "22:30", end: "03:30" },
        Sat: { start: "22:30", end: "03:30" }
      },
      job2Name: "Pearson Testing (Variable Days)",
      job2Hours: 14,
      job2Schedule: {
        Tue: { start: "13:00", end: "20:00" },
        Fri: { start: "13:00", end: "20:00" }
      },
      classSchedule: {},
      completedCourses: 2,
      totalCourses: 10,
      trackACourses: 1,
      trackBCourses: 2,
      studyHoursPerCourse: 11,
      dailySleepFloor: 7.0,
      termLengthWeeks: 10,
      lifeEvents: [
        { id: "gym", name: "Home Gym & Training", weeklyHours: 4 },
        { id: "dogs", name: "Hazel & Bronco Care", weeklyHours: 5 },
        { id: "career", name: "RedThread & Job Search", weeklyHours: 4 }
      ],
      specificDayEvents: [],
      deadlines: [
        {
          id: "dl_thu",
          title: "SNHU Discussion Initial Post",
          day: "Thu",
          time: "23:59",
          notes: "Finish before 10:30 PM Amazon shift starts."
        },
        {
          id: "dl_sun",
          title: "2 Peer Replies + Module Drop",
          day: "Sun",
          time: "23:59",
          notes: "Primary deep-work block on open Sunday."
        }
      ],
      customDayBlocks: {}
    };

    function calcShiftDurationHours(startStr, endStr) {
      if (!startStr || !endStr) return 0;
      const [sh, sm] = startStr.split(":").map(Number);
      const [eh, em] = endStr.split(":").map(Number);
      if (isNaN(sh) || isNaN(eh)) return 0;
      let startMins = sh * 60 + (sm || 0);
      let endMins = eh * 60 + (em || 0);
      if (endMins <= startMins) endMins += 24 * 60; // overnight wrap
      return Math.round(((endMins - startMins) / 60) * 10) / 10;
    }

    function sumScheduleMapHours(schedMap) {
      if (!schedMap || typeof schedMap !== "object") return 0;
      let total = 0;
      ALL_DAYS.forEach((d) => {
        if (schedMap[d]) {
          total += calcShiftDurationHours(schedMap[d].start, schedMap[d].end);
        }
      });
      return Math.round(total * 10) / 10;
    }

    function formatDisplayTime(time24, formatMode) {
      if (!time24 || typeof time24 !== "string") return "";
      const [hRaw, mRaw] = time24.split(":").map(Number);
      if (isNaN(hRaw)) return time24;
      const mins = String(mRaw || 0).padStart(2, "0");
      if (formatMode === "24h") {
        return `${String(hRaw).padStart(2, "0")}:${mins}`;
      }
      const suffix = hRaw >= 12 ? "PM" : "AM";
      const h12 = hRaw % 12 === 0 ? 12 : hRaw % 12;
      return `${h12}:${mins} ${suffix}`;
    }

    function formatTimeRange(startStr, endStr, formatMode) {
      return `${formatDisplayTime(startStr, formatMode)}–${formatDisplayTime(endStr, formatMode)}`;
    }

    function sanitizeScheduleMap(rawMap, fallbackMap) {
      if (!rawMap || typeof rawMap !== "object") return { ...fallbackMap };
      const clean = {};
      ALL_DAYS.forEach((d) => {
        const entry = rawMap[d];
        if (entry && typeof entry.start === "string" && typeof entry.end === "string") {
          clean[d] = {
            start: entry.start.slice(0, 5),
            end: entry.end.slice(0, 5)
          };
        }
      });
      return clean;
    }

    function sanitizeImportedState(raw) {
      if (!raw || typeof raw !== "object") return null;
      const uiTheme = ["light", "dark", "auto"].includes(raw.uiTheme) ? raw.uiTheme : "auto";
      const degreeLevel = raw.degreeLevel === "grad" ? "grad" : "undergrad";
      const shiftMode = raw.shiftMode === "night" ? "night" : "day";
      const timeFormat = raw.timeFormat === "24h" ? "24h" : "12h";
      const totalCourses = Math.max(1, Math.min(80, Number(raw.totalCourses) || 40));
      const completedCourses = Math.max(0, Math.min(totalCourses, Number(raw.completedCourses) || 0));
      const lifeEvents = Array.isArray(raw.lifeEvents)
        ? raw.lifeEvents
            .filter((ev) => ev && typeof ev.name === "string" && !isNaN(Number(ev.weeklyHours)))
            .map((ev, idx) => ({
              id: String(ev.id || `${Date.now()}_${idx}`),
              name: ev.name.slice(0, 60),
              weeklyHours: Math.max(1, Math.min(35, Number(ev.weeklyHours)))
            }))
        : [];

      const deadlines = Array.isArray(raw.deadlines)
        ? raw.deadlines
            .filter((dl) => dl && typeof dl.title === "string")
            .map((dl, idx) => ({
              id: String(dl.id || `dl_${Date.now()}_${idx}`),
              title: dl.title.slice(0, 80),
              day: ALL_DAYS.includes(dl.day) ? dl.day : "Sun",
              time: typeof dl.time === "string" && /^\d{2}:\d{2}$/.test(dl.time) ? dl.time : "23:59",
              notes: typeof dl.notes === "string" ? dl.notes.slice(0, 140) : ""
            }))
        : BLANK_TEMPLATE.deadlines;

      const specificDayEvents = Array.isArray(raw.specificDayEvents)
        ? raw.specificDayEvents
            .filter((ev) => ev && typeof ev.title === "string" && ALL_DAYS.includes(ev.day))
            .map((ev, idx) => ({
              id: String(ev.id || `sde_${Date.now()}_${idx}`),
              weekOffset: [0, 1, 2].includes(Number(ev.weekOffset)) ? Number(ev.weekOffset) : 0,
              day: ev.day,
              category: ["meeting", "appointment", "recovery"].includes(ev.category) ? ev.category : "meeting",
              title: ev.title.slice(0, 60),
              start: typeof ev.start === "string" && /^\d{2}:\d{2}$/.test(ev.start) ? ev.start : "12:00",
              end: typeof ev.end === "string" && /^\d{2}:\d{2}$/.test(ev.end) ? ev.end : "13:00"
            }))
        : [];

      return {
        profileTitle: typeof raw.profileTitle === "string" && raw.profileTitle.trim()
          ? raw.profileTitle.slice(0, 80)
          : BLANK_TEMPLATE.profileTitle,
        uiTheme,
        degreeLevel,
        shiftMode,
        timeFormat,
        job1Name: typeof raw.job1Name === "string" ? raw.job1Name.slice(0, 80) : BLANK_TEMPLATE.job1Name,
        job1Hours: Math.max(0, Math.min(50, Number(raw.job1Hours) || 0)),
        job1Schedule: sanitizeScheduleMap(raw.job1Schedule, BLANK_TEMPLATE.job1Schedule),
        job2Name: typeof raw.job2Name === "string" ? raw.job2Name.slice(0, 80) : BLANK_TEMPLATE.job2Name,
        job2Hours: Math.max(0, Math.min(40, Number(raw.job2Hours) || 0)),
        job2Schedule: sanitizeScheduleMap(raw.job2Schedule, {}),
        classSchedule: sanitizeScheduleMap(raw.classSchedule, BLANK_TEMPLATE.classSchedule),
        completedCourses,
        totalCourses,
        trackACourses: Math.max(1, Math.min(7, Number(raw.trackACourses) || 2)),
        trackBCourses: Math.max(1, Math.min(7, Number(raw.trackBCourses) || 4)),
        studyHoursPerCourse: Math.max(5, Math.min(18, Number(raw.studyHoursPerCourse) || 9)),
        dailySleepFloor: Math.max(5, Math.min(9.5, Number(raw.dailySleepFloor) || 7.5)),
        termLengthWeeks: Math.max(4, Math.min(20, Number(raw.termLengthWeeks) || 15)),
        lifeEvents,
        specificDayEvents,
        deadlines,
        customDayBlocks: raw.customDayBlocks && typeof raw.customDayBlocks === "object" ? raw.customDayBlocks : {}
      };
    }

    function encodeStateToHash(stateObj) {
      const jsonStr = JSON.stringify(stateObj);
      const bytes = new TextEncoder().encode(jsonStr);
      let binary = "";
      for (let i = 0; i < bytes.length; i++) {
        binary += String.fromCharCode(bytes[i]);
      }
      return btoa(binary).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
    }

    function decodeStateFromHash(hashStr) {
      try {
        const clean = hashStr.replace(/^#plan=/, "").replace(/-/g, "+").replace(/_/g, "/");
        const padded = clean + "=".repeat((4 - (clean.length % 4)) % 4);
        const binary = atob(padded);
        const bytes = new Uint8Array(binary.length);
        for (let i = 0; i < binary.length; i++) {
          bytes[i] = binary.charCodeAt(i);
        }
        const jsonStr = new TextDecoder().decode(bytes);
        return sanitizeImportedState(JSON.parse(jsonStr));
      } catch (e) {
        return null;
      }
    }

    function getNextDayOfWeek(dayIndex, hour, minute) {
      const now = new Date();
      const result = new Date(now);
      result.setHours(hour, minute, 0, 0);
      const diff = (dayIndex + 7 - now.getDay()) % 7;
      result.setDate(now.getDate() + (diff === 0 && result <= now ? 7 : diff));
      return result;
    }

    function formatICSDate(date) {
      const pad = (n) => String(n).padStart(2, "0");
      return (
        date.getFullYear() +
        pad(date.getMonth() + 1) +
        pad(date.getDate()) +
        "T" +
        pad(date.getHours()) +
        pad(date.getMinutes()) +
        "00"
      );
    }

    function downloadICSReminders(completedCourses, totalCourses, deadlines) {
      const stamp = formatICSDate(new Date());
      const activeDeadlines = Array.isArray(deadlines) && deadlines.length > 0
        ? deadlines
        : BLANK_TEMPLATE.deadlines;

      const eventsBlock = activeDeadlines.map((dl, idx) => {
        const [hh, mm] = (dl.time || "23:59").split(":").map(Number);
        const dayIdx = DAY_TO_INDEX[dl.day] !== undefined ? DAY_TO_INDEX[dl.day] : 0;
        const icsByDay = DAY_TO_ICS[dl.day] || "SU";
        const dueEnd = getNextDayOfWeek(dayIdx, isNaN(hh) ? 23 : hh, isNaN(mm) ? 59 : mm);
        const dueStart = new Date(dueEnd.getTime() - 60 * 60 * 1000);
        const safeTitle = (dl.title || "Weekly Checkpoint").replace(/[\r\n]+/g, " ");
        const safeNotes = (dl.notes || "").replace(/[\r\n]+/g, " ");

        return [
          "BEGIN:VEVENT",
          `UID:studio168-dl-${idx}-${Date.now()}@planner.local`,
          `DTSTAMP:${stamp}`,
          `DTSTART:${formatICSDate(dueStart)}`,
          `DTEND:${formatICSDate(dueEnd)}`,
          `RRULE:FREQ=WEEKLY;BYDAY=${icsByDay}`,
          `SUMMARY:[4.0 PLANNER] ${safeTitle}`,
          `DESCRIPTION:${safeNotes} (Degree Progress: ${completedCourses}/${totalCourses} courses)`,
          "BEGIN:VALARM",
          "TRIGGER:-PT6H",
          "ACTION:DISPLAY",
          `DESCRIPTION:6 Hours Until ${safeTitle}`,
          "END:VALARM",
          "BEGIN:VALARM",
          "TRIGGER:-PT2H",
          "ACTION:DISPLAY",
          `DESCRIPTION:2 Hours Until ${safeTitle}`,
          "END:VALARM",
          "END:VEVENT"
        ].join("\r\n");
      }).join("\r\n");

      const icsContent = [
        "BEGIN:VCALENDAR",
        "VERSION:2.0",
        "PRODID:-//168 Studio//4.0 GPA Pacing Planner//EN",
        "CALSCALE:GREGORIAN",
        eventsBlock,
        "END:VCALENDAR"
      ].join("\r\n");

      const blob = new Blob([icsContent], { type: "text/calendar;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "4-0-gpa-deadlines.ics";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    function App() {
      const [loadedFromLink, setLoadedFromLink] = useState(false);
      const [activeView, setActiveView] = useState("pace"); // "pace" | "calendar"
      const [calendarTrack, setCalendarTrack] = useState("B"); // "A" | "B"
      const [weekOffset, setWeekOffset] = useState(0); // 0 = This Week, 1 = Next Week, 2 = Week +2

      const [state, setState] = useState(() => {
        if (window.location.hash && window.location.hash.startsWith("#plan=")) {
          const fromHash = decodeStateFromHash(window.location.hash);
          if (fromHash) return fromHash;
        }
        try {
          const saved = localStorage.getItem(STORAGE_KEY);
          if (saved) {
            const parsed = sanitizeImportedState(JSON.parse(saved));
            if (parsed) return parsed;
          }
        } catch (e) {}
        return BLANK_TEMPLATE;
      });

      const [newEventName, setNewEventName] = useState("");
      const [newEventHours, setNewEventHours] = useState(4);
      const [newDlTitle, setNewDlTitle] = useState("");
      const [newDlDay, setNewDlDay] = useState("Fri");
      const [newDlTime, setNewDlTime] = useState("23:59");
      const [newDlNotes, setNewDlNotes] = useState("");

      // One-off day event form states
      const [newDayEvDay, setNewDayEvDay] = useState("Tue");
      const [newDayEvCategory, setNewDayEvCategory] = useState("meeting");
      const [newDayEvTitle, setNewDayEvTitle] = useState("");
      const [newDayEvStart, setNewDayEvStart] = useState("14:00");
      const [newDayEvEnd, setNewDayEvEnd] = useState("15:00");

      const [toast, setToast] = useState({ msg: "", isError: false });
      const fileInputRef = useRef(null);

      useEffect(() => {
        if (window.location.hash && window.location.hash.startsWith("#plan=")) {
          const fromHash = decodeStateFromHash(window.location.hash);
          if (fromHash) {
            setLoadedFromLink(true);
            window.history.replaceState(null, "", window.location.pathname + window.location.search);
            triggerToast(`Synced schedule from shared link: "${fromHash.profileTitle}"`);
          }
        }
      }, []);

      useEffect(() => {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {}
      }, [state]);

      useEffect(() => {
        const rootEl = document.documentElement;
        const mq = window.matchMedia("(prefers-color-scheme: light)");
        const applyScreenTheme = () => {
          const mode = state.uiTheme || "auto";
          const useLight = mode === "light" || (mode === "auto" && mq.matches);
          rootEl.classList.toggle("theme-light", useLight);
          const metaTheme = document.querySelector('meta[name="theme-color"]');
          if (metaTheme) metaTheme.setAttribute("content", useLight ? "#f8fafc" : "#0b0f19");
        };
        applyScreenTheme();
        if (mq.addEventListener) {
          mq.addEventListener("change", applyScreenTheme);
          return () => mq.removeEventListener("change", applyScreenTheme);
        }
      }, [state.uiTheme]);

      const triggerToast = (msg, isError = false) => {
        setToast({ msg, isError });
        setTimeout(() => setToast({ msg: "", isError: false }), 3600);
      };

      const switchDegreeLevel = (level) => {
        setState((prev) => {
          if (level === "undergrad") {
            return {
              ...prev,
              degreeLevel: "undergrad",
              totalCourses: prev.totalCourses <= 16 ? 40 : prev.totalCourses,
              completedCourses: Math.min(prev.completedCourses, prev.totalCourses <= 16 ? 40 : prev.totalCourses),
              termLengthWeeks: 15,
              trackACourses: 2,
              trackBCourses: 4,
              studyHoursPerCourse: 9
            };
          } else {
            return {
              ...prev,
              degreeLevel: "grad",
              totalCourses: prev.totalCourses > 18 ? 10 : prev.totalCourses,
              completedCourses: Math.min(prev.completedCourses, prev.totalCourses > 18 ? 10 : prev.totalCourses),
              termLengthWeeks: 10,
              trackACourses: 1,
              trackBCourses: 2,
              studyHoursPerCourse: 11
            };
          }
        });
        triggerToast(
          level === "undergrad"
            ? "Switched to Undergraduate Mode (15-wk semesters, up to 80 courses)"
            : "Switched to Grad / Cert Mode (10-wk terms, 1–2 course pacing)"
        );
      };

      const switchShiftMode = (mode) => {
        setState((prev) => {
          if (mode === "night") {
            return {
              ...prev,
              shiftMode: "night",
              job1Schedule: {
                Mon: { start: "22:30", end: "03:30" },
                Wed: { start: "22:30", end: "03:30" },
                Thu: { start: "22:30", end: "03:30" },
                Sat: { start: "22:30", end: "03:30" }
              },
              job1Hours: 20,
              customDayBlocks: {}
            };
          } else {
            return {
              ...prev,
              shiftMode: "day",
              job1Schedule: {
                Mon: { start: "09:00", end: "14:00" },
                Wed: { start: "09:00", end: "14:00" },
                Fri: { start: "09:00", end: "14:00" }
              },
              job1Hours: 15,
              customDayBlocks: {}
            };
          }
        });
        triggerToast(
          mode === "night"
            ? "Switched to Night-Shift Rhythm (Late overnight shifts & split sleep guard)"
            : "Switched to Day-Shift Rhythm (Daytime work & evening study blocks)"
        );
      };

      const toggleScheduleDay = (schedKey, day) => {
        setState((prev) => {
          const currentMap = { ...(prev[schedKey] || {}) };
          if (currentMap[day]) {
            delete currentMap[day];
          } else {
            const defaultSlot =
              schedKey === "classSchedule"
                ? { start: "10:00", end: "11:30" }
                : schedKey === "job2Schedule"
                ? { start: "13:00", end: "18:00" }
                : prev.shiftMode === "night"
                ? { start: "22:30", end: "03:30" }
                : { start: "09:00", end: "14:00" };
            currentMap[day] = defaultSlot;
          }
          const next = { ...prev, [schedKey]: currentMap };
          if (schedKey === "job1Schedule") {
            next.job1Hours = Math.min(50, Math.round(sumScheduleMapHours(currentMap)));
          } else if (schedKey === "job2Schedule") {
            next.job2Hours = Math.min(40, Math.round(sumScheduleMapHours(currentMap)));
          }
          return next;
        });
      };

      const updateScheduleDayTime = (schedKey, day, field, value) => {
        setState((prev) => {
          const currentMap = { ...(prev[schedKey] || {}) };
          if (!currentMap[day]) return prev;
          currentMap[day] = { ...currentMap[day], [field]: value };
          const next = { ...prev, [schedKey]: currentMap };
          if (schedKey === "job1Schedule") {
            next.job1Hours = Math.min(50, Math.round(sumScheduleMapHours(currentMap)));
          } else if (schedKey === "job2Schedule") {
            next.job2Hours = Math.min(40, Math.round(sumScheduleMapHours(currentMap)));
          }
          return next;
        });
      };

      const addSpecificDayEvent = (e) => {
        e.preventDefault();
        const trimmed = newDayEvTitle.trim();
        if (!trimmed) return;
        const newItem = {
          id: `sde_${Date.now()}`,
          weekOffset,
          day: newDayEvDay,
          category: newDayEvCategory,
          title: trimmed,
          start: newDayEvCategory === "recovery" ? "00:00" : newDayEvStart,
          end: newDayEvCategory === "recovery" ? "23:59" : newDayEvEnd
        };
        setState((prev) => ({
          ...prev,
          specificDayEvents: [...(prev.specificDayEvents || []), newItem]
        }));
        setNewDayEvTitle("");
        triggerToast(
          newDayEvCategory === "recovery"
            ? `Added Off-Duty / Recovery day on ${newDayEvDay}: "${trimmed}"`
            : `Added ${trimmed} to ${newDayEvDay}`
        );
      };

      const removeSpecificDayEvent = (id) => {
        setState((prev) => ({
          ...prev,
          specificDayEvents: (prev.specificDayEvents || []).filter((ev) => ev.id !== id)
        }));
      };

      const copyShareableLink = async () => {
        try {
          const encoded = encodeStateToHash(state);
          const baseUrl = window.location.href.split("#")[0];
          const shareUrl = `${baseUrl}#plan=${encoded}`;
          if (navigator.clipboard && navigator.clipboard.writeText) {
            await navigator.clipboard.writeText(shareUrl);
            triggerToast("Shareable link copied! Open it on any phone or laptop to sync.");
          } else {
            window.prompt("Copy your shareable 4.0 Planner link:", shareUrl);
          }
        } catch (err) {
          triggerToast("Could not copy link automatically. Try Backup JSON instead.", true);
        }
      };

      const exportJSONBackup = () => {
        const payload = {
          app: "168-Hour 4.0 GPA Pacing Planner",
          version: 2,
          exportedAt: new Date().toISOString(),
          data: state
        };
        const blob = new Blob([JSON.stringify(payload, null, 2)], {
          type: "application/json;charset=utf-8"
        });
        const url = URL.createObjectURL(blob);
        const dateTag = new Date().toISOString().slice(0, 10);
        const a = document.createElement("a");
        a.href = url;
        a.download = `4-0-planner-backup-${dateTag}.json`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        triggerToast("Exported JSON backup file");
      };

      const handleImportJSON = (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (event) => {
          try {
            const parsed = JSON.parse(event.target.result);
            const candidate = parsed && parsed.data ? parsed.data : parsed;
            const validated = sanitizeImportedState(candidate);
            if (!validated) {
              triggerToast("Invalid backup file format. No changes applied.", true);
              return;
            }
            setState(validated);
            triggerToast(`Restored schedule: "${validated.profileTitle}"`);
          } catch (err) {
            triggerToast("Could not read JSON file. Please select a valid backup.", true);
          } finally {
            e.target.value = "";
          }
        };
        reader.readAsText(file);
      };

      const updateField = (field, value) => {
        setState((prev) => ({ ...prev, [field]: value }));
      };

      const adjustCourses = (type, delta) => {
        setState((prev) => {
          if (type === "completed") {
            const nextCompleted = Math.max(0, Math.min(prev.totalCourses, prev.completedCourses + delta));
            return { ...prev, completedCourses: nextCompleted };
          } else {
            const nextTotal = Math.max(1, Math.min(80, prev.totalCourses + delta));
            const nextCompleted = Math.min(prev.completedCourses, nextTotal);
            return { ...prev, totalCourses: nextTotal, completedCourses: nextCompleted };
          }
        });
      };

      const adjustTrackCourses = (trackKey, delta) => {
        setState((prev) => {
          const nextVal = Math.max(1, Math.min(7, prev[trackKey] + delta));
          return { ...prev, [trackKey]: nextVal };
        });
      };

      const addLifeEvent = (e) => {
        e.preventDefault();
        const trimmed = newEventName.trim();
        const hrs = Number(newEventHours);
        if (!trimmed || isNaN(hrs) || hrs <= 0) return;
        setState((prev) => ({
          ...prev,
          lifeEvents: [
            ...prev.lifeEvents,
            { id: String(Date.now()), name: trimmed, weeklyHours: Math.min(35, hrs) }
          ]
        }));
        setNewEventName("");
        setNewEventHours(4);
      };

      const updateLifeEventHours = (id, nextHours) => {
        const hrs = Math.max(1, Math.min(35, Number(nextHours) || 1));
        setState((prev) => ({
          ...prev,
          lifeEvents: prev.lifeEvents.map((ev) =>
            ev.id === id ? { ...ev, weeklyHours: hrs } : ev
          )
        }));
      };

      const removeLifeEvent = (id) => {
        setState((prev) => ({
          ...prev,
          lifeEvents: prev.lifeEvents.filter((ev) => ev.id !== id)
        }));
      };

      const addDeadlineItem = (e) => {
        e.preventDefault();
        const trimmed = newDlTitle.trim();
        if (!trimmed) return;
        const newItem = {
          id: `dl_${Date.now()}`,
          title: trimmed,
          day: newDlDay,
          time: newDlTime || "23:59",
          notes: newDlNotes.trim()
        };
        setState((prev) => ({
          ...prev,
          deadlines: [...(prev.deadlines || []), newItem]
        }));
        setNewDlTitle("");
        setNewDlNotes("");
        triggerToast(`Added weekly deadline: ${trimmed} (${newDlDay})`);
      };

      const updateDeadlineField = (id, field, value) => {
        setState((prev) => ({
          ...prev,
          deadlines: (prev.deadlines || []).map((dl) =>
            dl.id === id ? { ...dl, [field]: value } : dl
          )
        }));
      };

      const removeDeadlineItem = (id) => {
        setState((prev) => ({
          ...prev,
          deadlines: (prev.deadlines || []).filter((dl) => dl.id !== id)
        }));
      };

      const nudgeDayStudy = (day, delta) => {
        setState((prev) => {
          const currentCustom = prev.customDayBlocks[day] !== undefined ? prev.customDayBlocks[day] : null;
          const base = currentCustom !== null ? currentCustom : 2;
          const next = Math.max(0, Math.min(12, base + delta));
          return {
            ...prev,
            customDayBlocks: { ...prev.customDayBlocks, [day]: next }
          };
        });
      };

      const metrics = useMemo(() => {
        const totalHours = 168;
        const completionPct =
          state.totalCourses > 0
            ? Math.min(100, Math.round((state.completedCourses / state.totalCourses) * 100))
            : 0;
        const coursesRemaining = Math.max(0, state.totalCourses - state.completedCourses);
        const sleepWeekly = state.dailySleepFloor * 7;
        const lifeEventsTotal = state.lifeEvents.reduce((acc, ev) => acc + ev.weeklyHours, 0);
        const workTotal = state.job1Hours + state.job2Hours;
        const lectureWeeklyTotal = sumScheduleMapHours(state.classSchedule);

        const buildScenario = (trackKey, coursesCount) => {
          const activeCourses = coursesRemaining === 0 ? 0 : Math.min(coursesRemaining, coursesCount);
          const studyHours = activeCourses * state.studyHoursPerCourse;
          const remainingTerms =
            coursesRemaining === 0 ? 0 : Math.ceil(coursesRemaining / coursesCount);
          const sundayDropHours = Number((studyHours * 0.4).toFixed(1));
          const committed = workTotal + studyHours + lifeEventsTotal + sleepWeekly;
          const freeBuffer = Math.max(0, Number((totalHours - committed).toFixed(1)));
          const overloadHours = Math.max(0, Number((committed - totalHours).toFixed(1)));

          const activeLoadPenalty = Math.max(0, (workTotal + studyHours + lifeEventsTotal - 58) * 2.1);
          const sleepPenalty = Math.max(0, (7 - state.dailySleepFloor) * 14);
          const overflowPenalty = overloadHours * 10;
          const shieldIntegrity = Math.max(
            0,
            Math.min(100, Math.round(100 - activeLoadPenalty - sleepPenalty - overflowPenalty))
          );

          // Estimated GPA Probability Scale
          let estGpaRange = "3.9 – 4.0";
          let probLabel = "High 4.0 Lock";
          if (overloadHours > 0 || shieldIntegrity < 45) {
            estGpaRange = "3.0 – 3.4";
            probLabel = "High Burnout Risk";
          } else if (shieldIntegrity < 65) {
            estGpaRange = "3.4 – 3.7";
            probLabel = "Moderate Strain";
          } else if (shieldIntegrity < 82) {
            estGpaRange = "3.7 – 3.9";
            probLabel = "Solid A/A- Pace";
          }

          let status = "SUSTAINABLE";
          let statusColor = "text-emerald-300 border-emerald-500/40 bg-emerald-500/10";
          if (shieldIntegrity < 50 || overloadHours > 0) {
            status = "OVERLOAD";
            statusColor = "text-rose-300 border-rose-500/40 bg-rose-500/10";
          } else if (shieldIntegrity < 75) {
            status = "TIGHT";
            statusColor = "text-amber-300 border-amber-500/40 bg-amber-500/10";
          }

          return {
            trackKey,
            coursesCount,
            studyHours,
            remainingTerms,
            sundayDropHours,
            freeBuffer,
            overloadHours,
            shieldIntegrity,
            estGpaRange,
            probLabel,
            status,
            statusColor
          };
        };

        return {
          completionPct,
          coursesRemaining,
          sleepWeekly,
          lifeEventsTotal,
          workTotal,
          lectureWeeklyTotal,
          trackA: buildScenario("trackACourses", state.trackACourses),
          trackB: buildScenario("trackBCourses", state.trackBCourses)
        };
      }, [state]);

      // Compute real calendar dates for the selected week (This Week, Next Week, Week +2)
      const weekDates = useMemo(() => {
        const now = new Date();
        const todayMidnight = new Date(now.getFullYear(), now.getMonth(), now.getDate());
        const jsDay = todayMidnight.getDay(); // 0=Sun..6=Sat
        const diffToMon = jsDay === 0 ? -6 : 1 - jsDay;
        const monday = new Date(todayMidnight);
        monday.setDate(todayMidnight.getDate() + diffToMon + weekOffset * 7);

        const map = {};
        ALL_DAYS.forEach((dayName, idx) => {
          const d = new Date(monday);
          d.setDate(monday.getDate() + idx);
          const monthShort = d.toLocaleDateString("en-US", { month: "short" });
          const dayNum = d.getDate();
          map[dayName] = {
            dateLabel: `${monthShort} ${dayNum}`,
            isToday: d.getTime() === todayMidnight.getTime()
          };
        });
        const sunday = new Date(monday);
        sunday.setDate(monday.getDate() + 6);
        map._rangeLabel = `${monday.toLocaleDateString("en-US", { month: "short", day: "numeric" })} – ${sunday.toLocaleDateString("en-US", { month: "short", day: "numeric" })}`;
        return map;
      }, [weekOffset]);

      // Auto-generated 7-day calendar schedule with per-day variable shifts, one-off events & circadian blurbs
      const weeklyCalendarDays = useMemo(() => {
        const selectedScenario = calendarTrack === "A" ? metrics.trackA : metrics.trackB;
        const j1Map = state.job1Schedule || {};
        const j2Map = state.job2Schedule || {};
        const clsMap = state.classSchedule || {};

        const j1MapSum = sumScheduleMapHours(j1Map);
        const j2MapSum = sumScheduleMapHours(j2Map);
        const j1Scale = j1MapSum > 0 ? state.job1Hours / j1MapSum : 0;
        const j2Scale = j2MapSum > 0 ? state.job2Hours / j2MapSum : 0;

        // Check for overnight shift on previous day colliding with early morning shift/class next day
        const hasOvernightShift = (dayName) => {
          const checkSlot = (slot) => {
            if (!slot) return false;
            const sh = Number(slot.start.split(":")[0]);
            const eh = Number(slot.end.split(":")[0]);
            return sh >= 20 || eh <= 5;
          };
          return checkSlot(j1Map[dayName]) || checkSlot(j2Map[dayName]);
        };

        const hasEarlyMorningStart = (dayName) => {
          const checkEarly = (slot) => {
            if (!slot) return false;
            const sh = Number(slot.start.split(":")[0]);
            return sh >= 5 && sh <= 9;
          };
          return checkEarly(j1Map[dayName]) || checkEarly(j2Map[dayName]) || checkEarly(clsMap[dayName]);
        };

        const weights = ALL_DAYS.map((day, idx) => {
          const prevDay = ALL_DAYS[(idx + 6) % 7];
          const dayOneOffs = (state.specificDayEvents || []).filter(
            (ev) => (ev.weekOffset || 0) === weekOffset && ev.day === day
          );
          const hasSickOrOffDay = dayOneOffs.some((ev) => ev.category === "recovery");

          const j1Raw = j1Map[day] ? calcShiftDurationHours(j1Map[day].start, j1Map[day].end) : 0;
          const j2Raw = j2Map[day] ? calcShiftDurationHours(j2Map[day].start, j2Map[day].end) : 0;
          const clsRaw = clsMap[day] ? calcShiftDurationHours(clsMap[day].start, clsMap[day].end) : 0;
          const oneOffHrs = dayOneOffs.reduce(
            (acc, ev) => acc + (ev.category === "recovery" ? 0 : calcShiftDurationHours(ev.start, ev.end)),
            0
          );

          const w1 = hasSickOrOffDay ? 0 : Number((j1Raw * j1Scale).toFixed(1));
          const w2 = hasSickOrOffDay ? 0 : Number((j2Raw * j2Scale).toFixed(1));
          const workHrs = Number((w1 + w2).toFixed(1));
          const lifeBase = Number((metrics.lifeEventsTotal / 7).toFixed(1));
          const lifeHrs = Number((lifeBase + oneOffHrs).toFixed(1));
          const sleepHrs = state.dailySleepFloor;
          const openHours = Math.max(1, 24 - workHrs - lifeHrs - sleepHrs - clsRaw);
          const circadianCollision = !hasSickOrOffDay && hasOvernightShift(prevDay) && hasEarlyMorningStart(day);

          return {
            day,
            workHrs,
            clsRaw,
            lifeHrs,
            sleepHrs,
            openHours,
            hasSickOrOffDay,
            dayOneOffs,
            circadianCollision
          };
        });

        const totalOpenWeight = weights.reduce((acc, w) => acc + w.openHours, 0) || 1;

        return weights.map((w) => {
          const autoStudy = w.hasSickOrOffDay
            ? 0
            : Number(((w.openHours / totalOpenWeight) * selectedScenario.studyHours).toFixed(1));
          const studyHrs =
            state.customDayBlocks[w.day] !== undefined
              ? state.customDayBlocks[w.day]
              : Math.max(w.clsRaw, autoStudy);
          const used = w.workHrs + studyHrs + w.lifeHrs + w.sleepHrs;
          const freeHrs = Math.max(0, Number((24 - used).toFixed(1)));
          const isOver24 = used > 24.1;

          // Build per-day shift & class pills
          const shiftBadges = [];
          if (!w.hasSickOrOffDay && j1Map[w.day]) {
            shiftBadges.push({
              name: state.job1Name || "Job 1",
              range: formatTimeRange(j1Map[w.day].start, j1Map[w.day].end, state.timeFormat),
              color: "text-violet-300 bg-violet-500/15 border-violet-500/30"
            });
          }
          if (!w.hasSickOrOffDay && j2Map[w.day]) {
            shiftBadges.push({
              name: state.job2Name || "Job 2",
              range: formatTimeRange(j2Map[w.day].start, j2Map[w.day].end, state.timeFormat),
              color: "text-amber-300 bg-amber-500/15 border-amber-500/30"
            });
          }
          if (clsMap[w.day]) {
            shiftBadges.push({
              name: "Class",
              range: formatTimeRange(clsMap[w.day].start, clsMap[w.day].end, state.timeFormat),
              color: "text-sky-300 bg-sky-500/15 border-sky-500/30"
            });
          }

          const dayDeadlines = (state.deadlines || []).filter((dl) => dl.day === w.day);

          // Smart daily outlook blurb
          let dayTypeTitle = "Balanced Day";
          let dayBlurb = "Healthy mix of obligations and open breathing room for coursework or rest.";

          if (w.hasSickOrOffDay) {
            dayTypeTitle = "Sick / Off-Duty Recovery";
            dayBlurb = "Work shifts paused for recovery or personal leave—redistribute study hours when ready.";
          } else if (isOver24) {
            dayTypeTitle = "Overbooked (>24h)";
            dayBlurb = "Commitments exceed 24 hours—trim study or shift blocks to avoid sleep debt.";
          } else if (w.circadianCollision) {
            dayTypeTitle = "Circadian Turnaround";
            dayBlurb = "Overnight shift ends right before a morning start—nap immediately and keep study light.";
          } else if (w.workHrs >= 9) {
            dayTypeTitle = "Heavy Workday";
            dayBlurb = "Long work block today—stick to quick flashcards or light reading only.";
          } else if (dayDeadlines.length > 0 && w.workHrs > 0) {
            dayTypeTitle = "Shift + Deadline Crunch";
            dayBlurb = `Submit ${dayDeadlines[0].title} before your shift window begins.`;
          } else if (dayDeadlines.length > 0 && w.workHrs === 0) {
            dayTypeTitle = "Deadline & Deep Focus";
            dayBlurb = `Zero work shifts today—ideal window to knock out ${dayDeadlines[0].title}.`;
          } else if (w.workHrs === 0 && studyHrs >= 3) {
            dayTypeTitle = "Deep Study Block";
            dayBlurb = "Open day with zero work shifts—prime time for papers, projects, or exam prep.";
          } else if (w.workHrs === 0 && freeHrs >= 7) {
            dayTypeTitle = "Recovery & Recharge";
            dayBlurb = "High free-time buffer—catch up on sleep, errands, or get ahead on next week.";
          }

          const dateMeta = weekDates[w.day] || { dateLabel: "", isToday: false };

          return {
            ...w,
            dateLabel: dateMeta.dateLabel,
            isToday: dateMeta.isToday,
            studyHrs,
            freeHrs,
            isOver24,
            shiftBadges,
            dayDeadlines,
            dayTypeTitle,
            dayBlurb
          };
        });
      }, [state, calendarTrack, metrics, weekDates, weekOffset]);

      const renderStackedBar = (scenario, titleLabel) => {
        const segments = [
          { label: state.job1Name || "Job 1", hrs: state.job1Hours, color: "bg-violet-500" },
          { label: state.job2Name || "Job 2", hrs: state.job2Hours, color: "bg-amber-400" },
          { label: "Course Study", hrs: scenario.studyHours, color: "bg-sky-400" },
          { label: "Life & Commute", hrs: metrics.lifeEventsTotal, color: "bg-teal-400" },
          { label: "Sleep Floor", hrs: metrics.sleepWeekly, color: "bg-indigo-500" },
          { label: "Free Buffer", hrs: scenario.freeBuffer, color: "bg-emerald-400" }
        ];

        const scaleDenom = Math.max(
          168,
          state.job1Hours +
            state.job2Hours +
            scenario.studyHours +
            metrics.lifeEventsTotal +
            metrics.sleepWeekly +
            scenario.freeBuffer
        );

        return (
          <div className="bg-slate-900/90 border border-slate-800/90 rounded-2xl p-5 shadow-lg">
            <div className="flex flex-wrap items-center justify-between gap-3 mb-3">
              <div>
                <div className="flex items-center gap-2">
                  <h3 className="text-base font-bold text-white">{titleLabel}</h3>
                  {/* Interactive +/- Course Load Stepper (e.g. if waitlisted from 4 down to 3) */}
                  <div className="inline-flex items-center gap-1.5 bg-slate-950 border border-slate-800 rounded-lg px-2 py-0.5">
                    <button
                      onClick={() => adjustTrackCourses(scenario.trackKey, -1)}
                      className="w-5 h-5 rounded bg-slate-800 hover:bg-slate-700 font-mono-hud text-xs font-bold text-sky-300"
                      title="Drop a course (e.g. waitlisted)"
                    >
                      −
                    </button>
                    <span className="font-mono-hud text-xs font-bold text-sky-300 px-1">
                      {scenario.coursesCount} {scenario.coursesCount === 1 ? "Course" : "Courses"}
                    </span>
                    <button
                      onClick={() => adjustTrackCourses(scenario.trackKey, 1)}
                      className="w-5 h-5 rounded bg-slate-800 hover:bg-slate-700 font-mono-hud text-xs font-bold text-sky-300"
                      title="Add a course"
                    >
                      +
                    </button>
                  </div>
                </div>
                <p className="text-xs text-slate-400 mt-1">
                  <strong className="text-slate-200">{scenario.remainingTerms}</strong>{" "}
                  {state.termLengthWeeks}-wk {state.degreeLevel === "grad" ? "terms" : "semesters"} left •{" "}
                  <span className="text-sky-300">~{scenario.sundayDropHours}h weekend crunch</span>
                </p>
              </div>

              <div className="flex flex-col items-end">
                <span
                  className={`font-mono-hud text-xs font-bold px-2.5 py-1 rounded-lg border ${scenario.statusColor}`}
                >
                  {scenario.shieldIntegrity}% • {scenario.status}
                </span>
              </div>
            </div>

            {/* 4.0 GPA Probability Estimator Scale */}
            <div className="bg-slate-950/90 border border-slate-800/80 rounded-xl px-3.5 py-2.5 mb-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div className="flex items-center gap-2 text-xs">
                <span className="text-slate-400 font-medium">4.0 GPA Estimator:</span>
                <span className="font-mono-hud font-bold text-white">{scenario.estGpaRange}</span>
                <span className="text-slate-500">({scenario.probLabel})</span>
              </div>
              <div className="flex items-center gap-2 w-full sm:w-44">
                <div className="flex-1 h-2 bg-slate-800 rounded-full overflow-hidden">
                  <div
                    style={{ width: `${scenario.shieldIntegrity}%` }}
                    className={`h-full rounded-full transition-all duration-300 ${
                      scenario.shieldIntegrity >= 75
                        ? "bg-emerald-400"
                        : scenario.shieldIntegrity >= 50
                        ? "bg-amber-400"
                        : "bg-rose-400"
                    }`}
                  />
                </div>
                <span className="font-mono-hud text-[11px] font-bold text-slate-300 w-9 text-right">
                  {scenario.shieldIntegrity}%
                </span>
              </div>
            </div>

            {/* 168-Hour Stacked Bar */}
            <div className="w-full h-7 bg-slate-950 rounded-xl overflow-hidden flex border border-slate-800">
              {segments.map((seg, i) => {
                if (seg.hrs <= 0) return null;
                const widthPct = (seg.hrs / scaleDenom) * 100;
                return (
                  <div
                    key={i}
                    style={{ width: `${widthPct}%` }}
                    title={`${seg.label}: ${seg.hrs} hrs/wk (${Math.round((seg.hrs / 168) * 100)}%)`}
                    className={`${seg.color} h-full transition-all duration-300 border-r border-slate-950/50 flex items-center justify-center overflow-hidden`}
                  >
                    {widthPct >= 7 && (
                      <span className="font-mono-hud text-[10px] font-extrabold text-slate-950">
                        {seg.hrs}h
                      </span>
                    )}
                  </div>
                );
              })}
            </div>

            <div className="mt-3 flex flex-wrap justify-between items-center text-xs text-slate-400 gap-2">
              <span>
                Weekly Study Load: <strong className="text-sky-300">{scenario.studyHours}h/wk</strong>
              </span>
              {scenario.overloadHours > 0 ? (
                <span className="text-rose-400 font-mono-hud font-bold">
                  OVER CAPACITY: +{scenario.overloadHours}h OVER 168H WEEK
                </span>
              ) : scenario.freeBuffer < 15 ? (
                <span className="text-amber-300 font-semibold">
                  Tight Buffer: {scenario.freeBuffer}h/wk free (&lt;15h recovery warning)
                </span>
              ) : (
                <span>
                  Unallocated Free Buffer:{" "}
                  <strong className="text-emerald-400">{scenario.freeBuffer}h/wk</strong>
                </span>
              )}
            </div>
          </div>
        );
      };

      return (
        <div className="max-w-5xl mx-auto px-4 py-8">
          {/* Header Bar */}
          <header className="flex flex-col xl:flex-row xl:items-center justify-between gap-4 pb-6 border-b border-slate-800">
            <div>
              <div className="flex items-center gap-2">
                <span className="inline-block w-2 h-2 rounded-full bg-sky-400"></span>
                <span className="font-mono-hud text-xs uppercase tracking-widest text-sky-400">
                  168-Hour Student Capacity Studio {loadedFromLink ? "• Synced via Link" : ""}
                </span>
              </div>
              <input
                type="text"
                value={state.profileTitle}
                onChange={(e) => updateField("profileTitle", e.target.value)}
                className="text-xl sm:text-2xl font-extrabold text-white bg-transparent border-b border-transparent hover:border-slate-700 focus:border-sky-400 focus:outline-none w-full mt-1"
                aria-label="Planner Title"
              />
            </div>

            <div className="flex flex-wrap items-center gap-2">
              {/* Screen Theme Toggle: Light / Dark / Auto */}
              <div className="inline-flex bg-slate-900 p-1 rounded-xl border border-slate-800 mr-1" title="Switch screen brightness between Light, Dark, and System Auto">
                {[
                  { id: "light", label: "Light" },
                  { id: "dark", label: "Dark" },
                  { id: "auto", label: "Auto" }
                ].map((opt) => (
                  <button
                    key={opt.id}
                    type="button"
                    onClick={() => updateField("uiTheme", opt.id)}
                    className={`text-xs font-bold px-2.5 py-1.5 rounded-lg transition ${
                      (state.uiTheme || "auto") === opt.id
                        ? "bg-sky-500 text-slate-950 shadow"
                        : "text-slate-400 hover:text-white"
                    }`}
                  >
                    {opt.label}
                  </button>
                ))}
              </div>

              {/* Day Shift vs. Night Shift Toggle */}
              <div className="inline-flex bg-slate-900 p-1 rounded-xl border border-slate-800 mr-1" title="Switch default shift rhythm between Day Shift and Night Shift">
                <button
                  onClick={() => switchShiftMode("day")}
                  className={`text-xs font-bold px-2.5 py-1.5 rounded-lg transition ${
                    (state.shiftMode || "day") === "day"
                      ? "bg-amber-400 text-slate-950 shadow"
                      : "text-slate-400 hover:text-white"
                  }`}
                >
                  ☀ Day Shift
                </button>
                <button
                  onClick={() => switchShiftMode("night")}
                  className={`text-xs font-bold px-2.5 py-1.5 rounded-lg transition ${
                    state.shiftMode === "night"
                      ? "bg-violet-500 text-white shadow"
                      : "text-slate-400 hover:text-white"
                  }`}
                >
                  ☾ Night Shift
                </button>
              </div>

              {/* Undergrad vs. Grad / Cert Switcher */}
              <div className="inline-flex bg-slate-900 p-1 rounded-xl border border-slate-800 mr-1">
                <button
                  onClick={() => switchDegreeLevel("undergrad")}
                  className={`text-xs font-bold px-3 py-1.5 rounded-lg transition ${
                    state.degreeLevel === "undergrad"
                      ? "bg-sky-500 text-slate-950 shadow"
                      : "text-slate-400 hover:text-white"
                  }`}
                >
                  Undergrad
                </button>
                <button
                  onClick={() => switchDegreeLevel("grad")}
                  className={`text-xs font-bold px-3 py-1.5 rounded-lg transition ${
                    state.degreeLevel === "grad"
                      ? "bg-sky-500 text-slate-950 shadow"
                      : "text-slate-400 hover:text-white"
                  }`}
                >
                  Grad / Cert
                </button>
              </div>

              {/* Civilian (12h) vs. Military (24h) Time Format Toggle */}
              <div className="inline-flex bg-slate-900 p-1 rounded-xl border border-slate-800 mr-1" title="Switch between 12-hour AM/PM and 24-hour Military time">
                <button
                  onClick={() => updateField("timeFormat", "12h")}
                  className={`font-mono-hud text-[11px] font-bold px-2.5 py-1.5 rounded-lg transition ${
                    state.timeFormat === "12h"
                      ? "bg-indigo-500 text-white shadow"
                      : "text-slate-400 hover:text-white"
                  }`}
                >
                  12h AM/PM
                </button>
                <button
                  onClick={() => updateField("timeFormat", "24h")}
                  className={`font-mono-hud text-[11px] font-bold px-2.5 py-1.5 rounded-lg transition ${
                    state.timeFormat === "24h"
                      ? "bg-indigo-500 text-white shadow"
                      : "text-slate-400 hover:text-white"
                  }`}
                >
                  24h Mil
                </button>
              </div>

              <button
                onClick={() => {
                  setState(NIGHT_OPS_PRESET);
                  triggerToast("Loaded Jamal's Night-Shift Grad Preset");
                }}
                className="text-xs font-semibold px-3 py-2 rounded-xl bg-slate-900 text-sky-300 border border-slate-700 hover:border-sky-500/50 transition"
              >
                Night-Shift Example
              </button>
              <button
                onClick={() => {
                  setState(BLANK_TEMPLATE);
                  triggerToast("Reset to Blank Student Template");
                }}
                className="text-xs font-semibold px-3 py-2 rounded-xl bg-slate-900 text-slate-300 border border-slate-700 hover:bg-slate-800 transition"
              >
                Reset
              </button>
              <button
                onClick={copyShareableLink}
                className="text-xs font-semibold px-3 py-2 rounded-xl bg-sky-500/15 text-sky-300 border border-sky-500/35 hover:bg-sky-500/25 transition"
              >
                Share Link
              </button>
              <button
                onClick={exportJSONBackup}
                className="text-xs font-semibold px-3 py-2 rounded-xl bg-slate-900 text-slate-300 border border-slate-700 hover:bg-slate-800 transition"
                title="Download JSON backup"
              >
                Backup
              </button>
              <button
                onClick={() => fileInputRef.current && fileInputRef.current.click()}
                className="text-xs font-semibold px-3 py-2 rounded-xl bg-slate-900 text-slate-300 border border-slate-700 hover:bg-slate-800 transition"
                title="Restore JSON backup"
              >
                Restore
              </button>
              <input
                ref={fileInputRef}
                type="file"
                accept=".json,application/json"
                onChange={handleImportJSON}
                className="hidden"
              />
              <button
                onClick={() => {
                  downloadICSReminders(state.completedCourses, state.totalCourses, state.deadlines);
                  triggerToast("Downloaded .ics Calendar Reminders for your active deadlines");
                }}
                className="text-xs font-bold px-3.5 py-2 rounded-xl bg-emerald-400 text-slate-950 hover:bg-emerald-300 transition shadow-md shadow-emerald-500/15"
              >
                + Calendar Alerts
              </button>
            </div>
          </header>

          {toast.msg && (
            <div
              className={`mt-4 px-4 py-2.5 rounded-xl text-xs font-medium border ${
                toast.isError
                  ? "bg-rose-950/90 border-rose-500/50 text-rose-200"
                  : "bg-sky-950/90 border-sky-500/40 text-sky-200"
              }`}
            >
              {toast.msg}
            </div>
          )}

          {/* Degree Completion Progress Bar */}
          <section className="mt-6 bg-slate-900/90 border border-slate-800/90 rounded-2xl p-5">
            <div className="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-3">
              <div>
                <span className="font-mono-hud text-xs uppercase tracking-wider text-sky-400">
                  {state.degreeLevel === "grad" ? "Graduate / Cert Program Progress" : "Undergraduate Degree Progress"}
                </span>
                <div className="flex items-baseline gap-3 mt-0.5 flex-wrap">
                  <span className="font-mono-hud text-3xl font-extrabold text-white">
                    {metrics.completionPct}%
                  </span>
                  <span className="text-sm text-slate-400">
                    ({state.completedCourses} of {state.totalCourses} courses done •{" "}
                    <strong className="text-slate-200">{metrics.coursesRemaining} left</strong>)
                  </span>
                </div>
              </div>

              {/* Add / Remove Courses & Term Length Controls */}
              <div className="flex flex-wrap items-center gap-2.5">
                <div className="bg-slate-950 border border-slate-800 rounded-xl px-3 py-1.5 flex items-center gap-2">
                  <span className="text-xs text-slate-400">Completed:</span>
                  <button
                    onClick={() => adjustCourses("completed", -1)}
                    className="w-6 h-6 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono-hud font-bold text-sky-300"
                  >
                    −
                  </button>
                  <span className="font-mono-hud text-sm font-bold w-6 text-center">
                    {state.completedCourses}
                  </span>
                  <button
                    onClick={() => adjustCourses("completed", 1)}
                    className="w-6 h-6 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono-hud font-bold text-sky-300"
                  >
                    +
                  </button>
                </div>

                <div className="bg-slate-950 border border-slate-800 rounded-xl px-3 py-1.5 flex items-center gap-2">
                  <span className="text-xs text-slate-400">Total Courses:</span>
                  <button
                    onClick={() => adjustCourses("total", -1)}
                    className="w-6 h-6 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono-hud font-bold text-sky-300"
                  >
                    −
                  </button>
                  <span className="font-mono-hud text-sm font-bold w-6 text-center">
                    {state.totalCourses}
                  </span>
                  <button
                    onClick={() => adjustCourses("total", 1)}
                    className="w-6 h-6 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono-hud font-bold text-sky-300"
                  >
                    +
                  </button>
                </div>

                <div className="bg-slate-950 border border-slate-800 rounded-xl px-3 py-1.5 flex items-center gap-2">
                  <span className="text-xs text-slate-400">Wks/Term:</span>
                  <button
                    onClick={() => updateField("termLengthWeeks", Math.max(4, state.termLengthWeeks - 1))}
                    className="w-6 h-6 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono-hud font-bold text-sky-300"
                  >
                    −
                  </button>
                  <span className="font-mono-hud text-sm font-bold w-6 text-center">
                    {state.termLengthWeeks}
                  </span>
                  <button
                    onClick={() => updateField("termLengthWeeks", Math.min(20, state.termLengthWeeks + 1))}
                    className="w-6 h-6 rounded-lg bg-slate-800 hover:bg-slate-700 font-mono-hud font-bold text-sky-300"
                  >
                    +
                  </button>
                </div>
              </div>
            </div>

            <div className="w-full h-3.5 bg-slate-950 rounded-full overflow-hidden border border-slate-800 p-0.5">
              <div
                style={{ width: `${metrics.completionPct}%` }}
                className="h-full rounded-full bg-gradient-to-r from-sky-400 via-indigo-400 to-emerald-400 transition-all duration-500"
              />
            </div>
          </section>

          {/* Main Grid: Left Controls + Right View (Pace Bars OR Auto Weekly Calendar) */}
          <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 mt-6">
            {/* Left Column: Sliders & Life Commitments */}
            <div className="lg:col-span-5 space-y-6">
              <div className="bg-slate-900/90 border border-slate-800/90 rounded-2xl p-5 space-y-4">
                <div className="flex justify-between items-center">
                  <h2 className="font-mono-hud text-xs uppercase tracking-wider text-sky-400">
                    Weekly Hours &amp; Recovery
                  </h2>
                  <span className="font-mono-hud text-xs text-slate-400">
                    Work: <strong className="text-white">{metrics.workTotal}h/wk</strong>
                  </span>
                </div>

                <div>
                  <div className="flex justify-between text-xs mb-1">
                    <input
                      type="text"
                      value={state.job1Name}
                      onChange={(e) => updateField("job1Name", e.target.value)}
                      className="text-slate-200 font-semibold bg-transparent border-b border-slate-800 focus:border-violet-400 focus:outline-none w-3/4"
                    />
                    <span className="font-mono-hud font-bold text-violet-400">
                      {state.job1Hours}h/wk
                    </span>
                  </div>
                  <input
                    type="range"
                    min="0"
                    max="50"
                    step="1"
                    value={state.job1Hours}
                    onChange={(e) => updateField("job1Hours", Number(e.target.value))}
                    className="w-full"
                  />
                </div>

                <div>
                  <div className="flex justify-between text-xs mb-1">
                    <input
                      type="text"
                      value={state.job2Name}
                      onChange={(e) => updateField("job2Name", e.target.value)}
                      className="text-slate-200 font-semibold bg-transparent border-b border-slate-800 focus:border-amber-400 focus:outline-none w-3/4"
                    />
                    <span className="font-mono-hud font-bold text-amber-400">
                      {state.job2Hours}h/wk
                    </span>
                  </div>
                  <input
                    type="range"
                    min="0"
                    max="40"
                    step="1"
                    value={state.job2Hours}
                    onChange={(e) => updateField("job2Hours", Number(e.target.value))}
                    className="w-full"
                  />
                </div>

                <div>
                  <div className="flex justify-between text-xs mb-1">
                    <span className="text-slate-200 font-semibold">Study Hours per Course</span>
                    <span className="font-mono-hud font-bold text-sky-400">
                      {state.studyHoursPerCourse}h/wk
                    </span>
                  </div>
                  <input
                    type="range"
                    min="5"
                    max="18"
                    step="1"
                    value={state.studyHoursPerCourse}
                    onChange={(e) => updateField("studyHoursPerCourse", Number(e.target.value))}
                    className="w-full"
                  />
                </div>

                <div>
                  <div className="flex justify-between text-xs mb-1">
                    <span className="text-slate-200 font-semibold">Daily Sleep Floor</span>
                    <span className="font-mono-hud font-bold text-indigo-400">
                      {state.dailySleepFloor.toFixed(1)}h/day ({metrics.sleepWeekly}h/wk)
                    </span>
                  </div>
                  <input
                    type="range"
                    min="5"
                    max="9.5"
                    step="0.5"
                    value={state.dailySleepFloor}
                    onChange={(e) => updateField("dailySleepFloor", Number(e.target.value))}
                    className="w-full"
                  />
                </div>
              </div>

              {/* Life Commitments Manager with Live Adjustable Sliders */}
              <div className="bg-slate-900/90 border border-slate-800/90 rounded-2xl p-5">
                <div className="flex justify-between items-center mb-3">
                  <h2 className="font-mono-hud text-xs uppercase tracking-wider text-teal-400">
                    Life Commitments &amp; Commute
                  </h2>
                  <span className="font-mono-hud text-xs font-bold text-teal-300">
                    {metrics.lifeEventsTotal}h/wk
                  </span>
                </div>

                <form onSubmit={addLifeEvent} className="flex gap-2 mb-3">
                  <input
                    type="text"
                    placeholder="e.g., Gym, Commute, Family"
                    value={newEventName}
                    onChange={(e) => setNewEventName(e.target.value)}
                    className="flex-1 bg-slate-950 border border-slate-800 rounded-xl px-3 py-1.5 text-xs text-white placeholder-slate-500 focus:border-teal-400 focus:outline-none"
                  />
                  <input
                    type="number"
                    min="1"
                    max="30"
                    value={newEventHours}
                    onChange={(e) => setNewEventHours(e.target.value)}
                    className="w-16 bg-slate-950 border border-slate-800 rounded-xl px-2 py-1.5 text-xs font-mono-hud text-center text-white focus:border-teal-400 focus:outline-none"
                    title="Hours per week"
                  />
                  <button
                    type="submit"
                    className="text-xs font-bold px-3 py-1.5 rounded-xl bg-teal-500/20 text-teal-300 border border-teal-500/40 hover:bg-teal-500/30"
                  >
                    + Add
                  </button>
                </form>

                {state.lifeEvents.length === 0 ? (
                  <p className="text-xs text-slate-500 italic">
                    No life blocks added yet. Add recurring weekly commitments above.
                  </p>
                ) : (
                  <ul className="space-y-2.5">
                    {state.lifeEvents.map((ev) => (
                      <li
                        key={ev.id}
                        className="bg-slate-950/90 border border-slate-800/90 rounded-xl px-3 py-2.5 text-xs space-y-1.5"
                      >
                        <div className="flex items-center justify-between gap-2">
                          <span className="text-slate-200 font-medium truncate">{ev.name}</span>
                          <div className="flex items-center gap-2.5 shrink-0">
                            <span className="font-mono-hud text-teal-300 font-bold">
                              {ev.weeklyHours}h/wk
                            </span>
                            <button
                              onClick={() => removeLifeEvent(ev.id)}
                              className="text-slate-500 hover:text-rose-400 font-mono-hud font-bold"
                              title="Remove commitment"
                            >
                              ✕
                            </button>
                          </div>
                        </div>
                        <input
                          type="range"
                          min="1"
                          max="30"
                          step="1"
                          value={ev.weeklyHours}
                          onChange={(e) => updateLifeEventHours(ev.id, e.target.value)}
                          className="w-full h-1.5"
                          aria-label={`Adjust weekly hours for ${ev.name}`}
                        />
                      </li>
                    ))}
                  </ul>
                )}
              </div>
            </div>

            {/* Right Column: View Switcher + Side-by-Side Comparison OR Weekly Calendar */}
            <div className="lg:col-span-7 space-y-5">
              {/* View Switcher & Color Legend */}
              <div className="bg-slate-900/70 border border-slate-800/90 rounded-2xl px-4 py-3 flex flex-wrap items-center justify-between gap-3">
                <div className="inline-flex bg-slate-950 p-1 rounded-xl border border-slate-800">
                  <button
                    onClick={() => setActiveView("pace")}
                    className={`text-xs font-bold px-3 py-1.5 rounded-lg transition ${
                      activeView === "pace"
                        ? "bg-sky-500 text-slate-950"
                        : "text-slate-400 hover:text-white"
                    }`}
                  >
                    168h Pace Bars
                  </button>
                  <button
                    onClick={() => setActiveView("calendar")}
                    className={`text-xs font-bold px-3 py-1.5 rounded-lg transition ${
                      activeView === "calendar"
                        ? "bg-sky-500 text-slate-950"
                        : "text-slate-400 hover:text-white"
                    }`}
                  >
                    Auto Weekly Calendar
                  </button>
                </div>

                <div className="flex flex-wrap gap-x-3 gap-y-1.5 text-[11px] text-slate-300">
                  <span className="flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-violet-500"></span> Job 1
                  </span>
                  <span className="flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-amber-400"></span> Job 2
                  </span>
                  <span className="flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-sky-400"></span> Study
                  </span>
                  <span className="flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-teal-400"></span> Life
                  </span>
                  <span className="flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-indigo-500"></span> Sleep
                  </span>
                  <span className="flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-emerald-400"></span> Free
                  </span>
                </div>
              </div>

              {activeView === "pace" ? (
                <>
                  {renderStackedBar(metrics.trackA, "Track A: Lighter / Part-Time Pace")}
                  {renderStackedBar(metrics.trackB, "Track B: Target / Full-Time Pace")}
                </>
              ) : (
                <div className="bg-slate-900/90 border border-slate-800/90 rounded-2xl p-5 space-y-4">
                  <div className="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-800">
                    <div>
                      <div className="flex flex-wrap items-center gap-2">
                        <h3 className="text-sm font-bold text-white">
                          Auto-Populated 7-Day Schedule
                        </h3>
                        <span className="font-mono-hud text-[11px] px-2 py-0.5 rounded-md bg-sky-500/15 text-sky-300 border border-sky-500/30">
                          {weekDates._rangeLabel}
                        </span>
                      </div>
                      <p className="text-xs text-slate-400 mt-1">
                        Set individual shift times per day (great for variable Pearson schedules, client gigs, or different class times) and peek up to 2 weeks ahead.
                      </p>
                    </div>

                    <div className="flex flex-wrap items-center gap-2">
                      {/* Multi-Week Lookahead Toggle */}
                      <div className="inline-flex bg-slate-950 p-0.5 rounded-lg border border-slate-800">
                        {[
                          { offset: 0, label: "This Wk" },
                          { offset: 1, label: "Next Wk" },
                          { offset: 2, label: "Wk +2" }
                        ].map((wk) => (
                          <button
                            key={wk.offset}
                            type="button"
                            onClick={() => setWeekOffset(wk.offset)}
                            className={`text-[11px] font-bold px-2 py-1 rounded-md transition ${
                              weekOffset === wk.offset
                                ? "bg-sky-500 text-slate-950"
                                : "text-slate-400 hover:text-white"
                            }`}
                          >
                            {wk.label}
                          </button>
                        ))}
                      </div>

                      <select
                        value={calendarTrack}
                        onChange={(e) => setCalendarTrack(e.target.value)}
                        className="bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-sky-300 font-semibold focus:outline-none"
                      >
                        <option value="A">
                          Load: {state.trackACourses} {state.trackACourses === 1 ? "Course" : "Courses"}
                        </option>
                        <option value="B">
                          Load: {state.trackBCourses} {state.trackBCourses === 1 ? "Course" : "Courses"}
                        </option>
                      </select>
                    </div>
                  </div>

                  {/* Per-Day Flexible Work Shifts, Side Hustle & Class/Lecture Schedule Builder */}
                  <div className="grid grid-cols-1 md:grid-cols-3 gap-3 bg-slate-950/90 border border-slate-800 rounded-xl p-3.5">
                    {[
                      {
                        key: "job1Schedule",
                        title: state.job1Name || "Primary Job",
                        totalHrs: `${state.job1Hours}h/wk`,
                        accentText: "text-violet-300",
                        activePill: "bg-violet-500/25 text-violet-200 border-violet-400"
                      },
                      {
                        key: "job2Schedule",
                        title: state.job2Name || "Secondary / Gig",
                        totalHrs: `${state.job2Hours}h/wk`,
                        accentText: "text-amber-300",
                        activePill: "bg-amber-500/25 text-amber-200 border-amber-400"
                      },
                      {
                        key: "classSchedule",
                        title: "Class / Lectures",
                        totalHrs: `${metrics.lectureWeeklyTotal}h/wk`,
                        accentText: "text-sky-300",
                        activePill: "bg-sky-500/25 text-sky-200 border-sky-400"
                      }
                    ].map((block) => {
                      const schedMap = state[block.key] || {};
                      const activeDays = ALL_DAYS.filter((d) => schedMap[d]);
                      return (
                        <div key={block.key} className="space-y-2 flex flex-col justify-between">
                          <div className="space-y-2">
                            <div className="flex items-center justify-between text-xs">
                              <span className={`font-bold truncate max-w-[130px] ${block.accentText}`}>
                                {block.title}
                              </span>
                              <span className="font-mono-hud text-[10px] text-slate-400">
                                {block.totalHrs}
                              </span>
                            </div>
                            <div className="flex flex-wrap gap-1">
                              {ALL_DAYS.map((d) => {
                                const active = Boolean(schedMap[d]);
                                return (
                                  <button
                                    key={d}
                                    type="button"
                                    onClick={() => toggleScheduleDay(block.key, d)}
                                    className={`text-[10px] font-mono-hud font-bold px-1.5 py-0.5 rounded border transition ${
                                      active
                                        ? block.activePill
                                        : "bg-slate-900 text-slate-500 border-slate-800 hover:text-slate-300"
                                    }`}
                                  >
                                    {d}
                                  </button>
                                );
                              })}
                            </div>
                          </div>

                          {/* Individual Per-Day Start & End Time Editors */}
                          {activeDays.length === 0 ? (
                            <p className="text-[10px] text-slate-500 italic pt-1">
                              Tap days above to set custom shift or lecture times.
                            </p>
                          ) : (
                            <div className="space-y-1.5 pt-1 border-t border-slate-800/80 max-h-36 overflow-y-auto pr-0.5">
                              {activeDays.map((d) => {
                                const slot = schedMap[d];
                                const dur = calcShiftDurationHours(slot.start, slot.end);
                                return (
                                  <div key={d} className="flex items-center gap-1 text-[10px] text-slate-300">
                                    <span className={`font-mono-hud font-bold w-7 shrink-0 ${block.accentText}`}>
                                      {d}
                                    </span>
                                    <input
                                      type="time"
                                      value={slot.start}
                                      onChange={(e) => updateScheduleDayTime(block.key, d, "start", e.target.value)}
                                      className="bg-slate-900 border border-slate-700 rounded px-1 py-0.5 text-[10px] text-white font-mono-hud w-full"
                                      aria-label={`${block.title} ${d} start time`}
                                    />
                                    <span className="text-slate-500">–</span>
                                    <input
                                      type="time"
                                      value={slot.end}
                                      onChange={(e) => updateScheduleDayTime(block.key, d, "end", e.target.value)}
                                      className="bg-slate-900 border border-slate-700 rounded px-1 py-0.5 text-[10px] text-white font-mono-hud w-full"
                                      aria-label={`${block.title} ${d} end time`}
                                    />
                                    <span className="font-mono-hud text-[9px] text-slate-400 w-7 text-right shrink-0">
                                      {dur}h
                                    </span>
                                  </div>
                                );
                              })}
                            </div>
                          )}
                        </div>
                      );
                    })}
                  </div>

                  {/* Single-Day Event / GroupMe Meeting / Sick or Bereavement Day Adder */}
                  <div className="bg-slate-950/90 border border-slate-800 rounded-xl p-3.5 space-y-2.5">
                    <div className="flex flex-wrap items-center justify-between gap-1">
                      <span className="font-mono-hud text-[11px] uppercase tracking-wider text-teal-400">
                        Add Single-Day Event for {weekOffset === 0 ? "This Week" : weekOffset === 1 ? "Next Week" : "Week +2"}
                      </span>
                      <span className="text-[11px] text-slate-400">
                        Meetings, appointments, sick or bereavement days • Delete anytime
                      </span>
                    </div>

                    <form onSubmit={addSpecificDayEvent} className="grid grid-cols-1 sm:grid-cols-12 gap-2">
                      <select
                        value={newDayEvDay}
                        onChange={(e) => setNewDayEvDay(e.target.value)}
                        className="sm:col-span-2 bg-slate-900 border border-slate-700 rounded-lg px-2 py-1.5 text-xs font-mono-hud font-bold text-white"
                        aria-label="Select Day"
                      >
                        {ALL_DAYS.map((d) => (
                          <option key={d} value={d}>
                            {d} ({weekDates[d]?.dateLabel})
                          </option>
                        ))}
                      </select>

                      <select
                        value={newDayEvCategory}
                        onChange={(e) => setNewDayEvCategory(e.target.value)}
                        className="sm:col-span-3 bg-slate-900 border border-slate-700 rounded-lg px-2 py-1.5 text-xs text-teal-300 font-semibold"
                        aria-label="Event Type"
                      >
                        <option value="meeting">Group Meeting</option>
                        <option value="appointment">Appointment</option>
                        <option value="recovery">Sick / Bereavement Day</option>
                      </select>

                      <input
                        type="text"
                        placeholder={
                          newDayEvCategory === "recovery"
                            ? "e.g., Sick Day, Bereavement, Mental Reset"
                            : "e.g., GroupMe Class Sync, Client Shoot, Doctor"
                        }
                        value={newDayEvTitle}
                        onChange={(e) => setNewDayEvTitle(e.target.value)}
                        className="sm:col-span-4 bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-white placeholder-slate-500 focus:border-teal-400 focus:outline-none"
                      />

                      {newDayEvCategory === "recovery" ? (
                        <div className="sm:col-span-2 flex items-center justify-center bg-rose-500/10 border border-rose-500/30 rounded-lg px-2 py-1.5 text-[10px] font-mono-hud text-rose-200">
                          Full-Day Off
                        </div>
                      ) : (
                        <div className="sm:col-span-2 flex items-center gap-1">
                          <input
                            type="time"
                            value={newDayEvStart}
                            onChange={(e) => setNewDayEvStart(e.target.value)}
                            className="bg-slate-900 border border-slate-700 rounded-lg px-1 py-1.5 text-[10px] font-mono-hud text-white w-1/2"
                            title="Start time"
                          />
                          <input
                            type="time"
                            value={newDayEvEnd}
                            onChange={(e) => setNewDayEvEnd(e.target.value)}
                            className="bg-slate-900 border border-slate-700 rounded-lg px-1 py-1.5 text-[10px] font-mono-hud text-white w-1/2"
                            title="End time"
                          />
                        </div>
                      )}

                      <button
                        type="submit"
                        className="sm:col-span-1 text-xs font-bold px-2 py-1.5 rounded-lg bg-teal-500/25 text-teal-200 border border-teal-500/40 hover:bg-teal-500/35"
                        title="Add to selected day"
                      >
                        +
                      </button>
                    </form>
                  </div>

                  {/* 7-Day Visual Cards with Real Calendar Dates, Day-Type Blurb & Auto-Populated Shift Times */}
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    {weeklyCalendarDays.map((d) => (
                      <div
                        key={d.day}
                        className={`bg-slate-950 border rounded-xl p-3.5 flex flex-col justify-between ${
                          d.isOver24 || d.circadianCollision
                            ? "border-amber-500/60"
                            : d.isToday
                            ? "border-sky-500/60"
                            : "border-slate-800"
                        }`}
                      >
                        <div>
                          <div className="flex items-center justify-between gap-1.5 mb-1.5">
                            <div className="flex items-center gap-1.5 flex-wrap">
                              <span className="font-mono-hud text-sm font-extrabold text-white">
                                {d.day}
                              </span>
                              <span className="font-mono-hud text-[11px] text-slate-400">
                                {d.dateLabel}
                              </span>
                              {d.isToday && (
                                <span className="text-[9px] font-mono-hud font-bold uppercase px-1.5 py-0.5 rounded bg-sky-500 text-slate-950">
                                  Today
                                </span>
                              )}
                              <span
                                className={`text-[10px] font-semibold px-2 py-0.5 rounded-full border ${
                                  d.circadianCollision
                                    ? "bg-amber-500/15 text-amber-300 border-amber-500/40"
                                    : "bg-slate-900 text-sky-300 border-slate-800"
                                }`}
                              >
                                {d.dayTypeTitle}
                              </span>
                            </div>
                            <span className="font-mono-hud text-[11px] text-emerald-400 font-bold shrink-0">
                              {d.freeHrs}h free
                            </span>
                          </div>

                          {/* Daily Outlook Blurb */}
                          <p className="text-[11px] text-slate-400 leading-relaxed mb-2.5">
                            {d.dayBlurb}
                          </p>

                          {/* Auto-Populated Shift, Class, One-Off Event & Deadline Pills */}
                          {(d.shiftBadges.length > 0 || d.dayOneOffs.length > 0 || d.dayDeadlines.length > 0) && (
                            <div className="flex flex-wrap gap-1.5 mb-2.5">
                              {d.shiftBadges.map((sb, idx) => (
                                <span
                                  key={idx}
                                  className={`text-[10px] font-mono-hud px-2 py-0.5 rounded border ${sb.color}`}
                                >
                                  {sb.name}: {sb.range}
                                </span>
                              ))}
                              {d.dayOneOffs.map((de) => (
                                <span
                                  key={de.id}
                                  className={`inline-flex items-center gap-1.5 text-[10px] font-mono-hud px-2 py-0.5 rounded border ${
                                    de.category === "recovery"
                                      ? "text-rose-200 bg-rose-500/20 border-rose-500/40"
                                      : "text-teal-200 bg-teal-500/20 border-teal-500/40"
                                  }`}
                                >
                                  <span>
                                    {de.title}
                                    {de.category === "recovery"
                                      ? " (Off-Duty)"
                                      : ` (${formatTimeRange(de.start, de.end, state.timeFormat)})`}
                                  </span>
                                  <button
                                    type="button"
                                    onClick={() => removeSpecificDayEvent(de.id)}
                                    className="hover:text-white font-bold leading-none"
                                    title="Delete this event"
                                  >
                                    ✕
                                  </button>
                                </span>
                              ))}
                              {d.dayDeadlines.map((dl) => (
                                <span
                                  key={dl.id}
                                  className="text-[10px] font-mono-hud px-2 py-0.5 rounded border text-emerald-300 bg-emerald-500/15 border-emerald-500/30"
                                >
                                  Due {formatDisplayTime(dl.time, state.timeFormat)}: {dl.title}
                                </span>
                              ))}
                            </div>
                          )}
                        </div>

                        <div>
                          {/* Mini 24-Hour Day Bar */}
                          <div className="w-full h-3 bg-slate-900 rounded-full overflow-hidden flex mb-2.5">
                            <div style={{ width: `${(d.workHrs / 24) * 100}%` }} className="bg-violet-500" />
                            <div style={{ width: `${(d.studyHrs / 24) * 100}%` }} className="bg-sky-400" />
                            <div style={{ width: `${(d.lifeHrs / 24) * 100}%` }} className="bg-teal-400" />
                            <div style={{ width: `${(d.sleepHrs / 24) * 100}%` }} className="bg-indigo-500" />
                            <div style={{ width: `${(d.freeHrs / 24) * 100}%` }} className="bg-emerald-400" />
                          </div>

                          <div className="flex items-center justify-between text-[11px] text-slate-400">
                            <span>
                              Work: <strong className="text-violet-300">{d.workHrs}h</strong> • Sleep:{" "}
                              <strong className="text-indigo-300">{d.sleepHrs}h</strong>
                            </span>

                            {/* Quick 1-Tap Study Nudge (- / + 1hr) */}
                            <div className="inline-flex items-center gap-1 bg-slate-900 px-1.5 py-0.5 rounded border border-slate-800">
                              <span className="text-sky-300 font-semibold">Study {d.studyHrs}h</span>
                              <button
                                onClick={() => nudgeDayStudy(d.day, -1)}
                                className="w-4 h-4 rounded bg-slate-800 hover:bg-slate-700 text-white font-mono-hud leading-none"
                                title="Reduce study time on this day by 1h"
                              >
                                -
                              </button>
                              <button
                                onClick={() => nudgeDayStudy(d.day, 1)}
                                className="w-4 h-4 rounded bg-slate-800 hover:bg-slate-700 text-white font-mono-hud leading-none"
                                title="Add 1h study time on this day"
                              >
                                +
                              </button>
                            </div>
                          </div>
                        </div>
                      </div>
                    ))}
                  </div>

                  {Object.keys(state.customDayBlocks).length > 0 && (
                    <div className="flex justify-end">
                      <button
                        onClick={() => updateField("customDayBlocks", {})}
                        className="text-xs text-sky-400 hover:text-sky-300 underline"
                      >
                        Auto-Rebalance All Days from Sliders
                      </button>
                    </div>
                  )}
                </div>
              )}

              {/* Editable Weekly Deadline Rhythm & Calendar Sync Card */}
              <div className="bg-slate-900/90 border border-slate-800/90 rounded-2xl p-5 space-y-4">
                <div className="flex flex-wrap items-center justify-between gap-2">
                  <div>
                    <h3 className="font-mono-hud text-xs uppercase tracking-wider text-sky-400">
                      Weekly Deadline Rhythm &amp; Calendar Sync
                    </h3>
                    <p className="text-xs text-slate-400 mt-0.5">
                      Edit, add, or remove weekly due dates below—exporting <code className="text-sky-300">+ Calendar Alerts</code> syncs all active items.
                    </p>
                  </div>
                </div>

                {/* Add New Deadline Checkpoint Form */}
                <form onSubmit={addDeadlineItem} className="grid grid-cols-1 sm:grid-cols-12 gap-2">
                  <input
                    type="text"
                    placeholder="Checkpoint title (e.g., Lab Report, Quiz)"
                    value={newDlTitle}
                    onChange={(e) => setNewDlTitle(e.target.value)}
                    className="sm:col-span-5 bg-slate-950 border border-slate-800 rounded-xl px-3 py-1.5 text-xs text-white placeholder-slate-500 focus:border-sky-400 focus:outline-none"
                  />
                  <select
                    value={newDlDay}
                    onChange={(e) => setNewDlDay(e.target.value)}
                    className="sm:col-span-2 bg-slate-950 border border-slate-800 rounded-xl px-2 py-1.5 text-xs text-slate-200 focus:border-sky-400 focus:outline-none"
                  >
                    {ALL_DAYS.map((d) => (
                      <option key={d} value={d}>{d}</option>
                    ))}
                  </select>
                  <input
                    type="time"
                    value={newDlTime}
                    onChange={(e) => setNewDlTime(e.target.value)}
                    className="sm:col-span-3 bg-slate-950 border border-slate-800 rounded-xl px-2 py-1.5 text-xs font-mono-hud text-white focus:border-sky-400 focus:outline-none"
                  />
                  <button
                    type="submit"
                    className="sm:col-span-2 text-xs font-bold px-3 py-1.5 rounded-xl bg-sky-500/20 text-sky-300 border border-sky-500/40 hover:bg-sky-500/30"
                  >
                    + Add
                  </button>
                  <input
                    type="text"
                    placeholder="Optional note (e.g., Finish before evening shift)"
                    value={newDlNotes}
                    onChange={(e) => setNewDlNotes(e.target.value)}
                    className="sm:col-span-12 bg-slate-950 border border-slate-800 rounded-xl px-3 py-1.5 text-xs text-slate-300 placeholder-slate-500 focus:border-sky-400 focus:outline-none"
                  />
                </form>

                {/* Editable List of Deadlines */}
                {(state.deadlines || []).length === 0 ? (
                  <p className="text-xs text-slate-500 italic">
                    No weekly deadlines listed. Add a checkpoint above to sync with your calendar.
                  </p>
                ) : (
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                    {(state.deadlines || []).map((dl) => (
                      <div
                        key={dl.id}
                        className="bg-slate-950 border border-slate-800 rounded-xl p-3 space-y-2"
                      >
                        <div className="flex items-center justify-between gap-2">
                          <div className="flex items-center gap-1.5">
                            <select
                              value={dl.day}
                              onChange={(e) => updateDeadlineField(dl.id, "day", e.target.value)}
                              className="bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 font-mono-hud font-bold text-amber-300 text-[11px]"
                            >
                              {ALL_DAYS.map((d) => (
                                <option key={d} value={d}>{d}</option>
                              ))}
                            </select>
                            <input
                              type="time"
                              value={dl.time}
                              onChange={(e) => updateDeadlineField(dl.id, "time", e.target.value)}
                              className="bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 font-mono-hud text-amber-200 text-[11px]"
                            />
                            <span className="font-mono-hud text-[10px] text-slate-400">
                              ({formatDisplayTime(dl.time, state.timeFormat)})
                            </span>
                          </div>
                          <button
                            onClick={() => removeDeadlineItem(dl.id)}
                            className="text-slate-500 hover:text-rose-400 font-mono-hud font-bold px-1"
                            title="Remove checkpoint"
                          >
                            ✕
                          </button>
                        </div>

                        <input
                          type="text"
                          value={dl.title}
                          onChange={(e) => updateDeadlineField(dl.id, "title", e.target.value)}
                          className="w-full bg-transparent border-b border-slate-800 focus:border-sky-400 focus:outline-none font-bold text-slate-100 pb-0.5"
                        />

                        <input
                          type="text"
                          value={dl.notes}
                          placeholder="Add reminder notes..."
                          onChange={(e) => updateDeadlineField(dl.id, "notes", e.target.value)}
                          className="w-full bg-transparent text-slate-400 focus:text-slate-200 focus:outline-none text-[11px]"
                        />
                      </div>
                    ))}
                  </div>
                )}
              </div>
            </div>
          </div>
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById("root"));
    root.render(<App />);
  </script>

  <script>
    if ("serviceWorker" in navigator) {
      window.addEventListener("load", () => {
        navigator.serviceWorker.register("./sw.js").catch((err) => {
          console.warn("Service worker registration skipped:", err);
        });
      });
    }
  </script>
</body>
</html>
