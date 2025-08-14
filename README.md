<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Mi LMS – Cursos en Línea (Gratis)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root { --brand:#2563eb; }
    html,body{font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;}
    .chip{ @apply text-xs font-medium px-2 py-1 rounded-full bg-blue-50 text-blue-600; }
    .btn{ @apply inline-flex items-center justify-center rounded-2xl px-4 py-2 font-semibold shadow-sm transition; }
    .btn-primary{ @apply bg-blue-600 text-white hover:bg-blue-700; }
    .btn-soft{ @apply bg-white text-gray-900 ring-1 ring-gray-200 hover:ring-gray-300; }
    .card{ @apply rounded-2xl border border-gray-200 bg-white shadow-sm hover:shadow-md transition; }
    .hidden-el{ display:none !important; }
  </style>
</head>
<body class="bg-gray-50 text-gray-800">
  <!-- Header -->
  <header class="sticky top-0 z-40 backdrop-blur supports-[backdrop-filter]:bg-white/70 bg-white/80 border-b border-gray-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <div class="w-8 h-8 rounded-xl bg-blue-600"></div>
        <span class="font-extrabold tracking-tight">Mi LMS</span>
        <span id="envBadge" class="ml-2 text-xs px-2 py-0.5 rounded-full bg-gray-100 text-gray-600">Local</span>
      </div>
      <nav class="flex items-center gap-3">
        <button class="btn btn-soft" id="catalogBtn">Catálogo</button>
        <button class="btn btn-soft" id="misCursosBtn">Mis cursos</button>
        <button class="btn btn-primary" id="loginBtn">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-2" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 3h4a2 2 0 0 1 2 2v4"/><path d="M10 14 21 3"/><path d="M21 10v10a2 2 0 0 1-2 2H9"/><path d="M3 15v4a2 2 0 0 0 2 2h4"/></svg>
          <span id="loginBtnText">Iniciar sesión</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Hero -->
  <section class="bg-gradient-to-br from-blue-600 to-indigo-600 text-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 grid md:grid-cols-2 gap-10 items-center">
      <div>
        <h1 class="text-4xl md:text-5xl font-extrabold leading-tight">Lanza tu academia online <span class="opacity-90">sin programar</span></h1>
        <p class="mt-4 text-white/90 max-w-2xl">Esta plantilla funciona al 100% en el navegador: catálogo de cursos, registro de alumnos, progreso, exámenes y certificado básico. Todo guardado en <em>LocalStorage</em> del navegador.</p>
        <div class="mt-6 flex gap-3">
          <a href="#catalogo" class="btn btn-soft">Ver catálogo</a>
          <button class="btn btn-primary" id="ctaComenzarBtn">Comenzar</button>
        </div>
        <p class="mt-2 text-sm text-white/80">Consejo: súbelo a GitHub Pages o Netlify para publicarlo gratis.</p>
      </div>
      <div class="relative">
        <div class="card p-4 bg-white/90 text-gray-900">
          <div class="flex items-center justify-between">
            <div class="text-sm font-semibold">Progreso del curso</div>
            <div class="text-xs text-gray-500" id="demoUser">Sin sesión</div>
          </div>
          <div class="mt-3 w-full bg-gray-100 rounded-full h-2">
            <div class="bg-blue-600 h-2 rounded-full" style="width:45%"></div>
          </div>
          <ul class="mt-4 text-sm space-y-1">
            <li>✔️ Módulo 1 • Introducción</li>
            <li>✔️ Módulo 2 • Fundamentos</li>
            <li>⏳ Módulo 3 • Evaluación</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- Main -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
    <!-- Catálogo -->
    <section id="catalogo">
      <div class="flex items-end justify-between mb-6">
        <div>
          <h2 class="text-2xl font-bold">Catálogo de cursos</h2>
          <p class="text-gray-600">Explora y matricúlate. Tu avance se guarda automáticamente.</p>
        </div>
        <div class="flex gap-2">
          <input id="searchInput" type="search" placeholder="Buscar…" class="px-3 py-2 rounded-xl border border-gray-200 bg-white w-56" />
          <select id="filterSelect" class="px-3 py-2 rounded-xl border border-gray-200 bg-white">
            <option value="">Todas las categorías</option>
          </select>
        </div>
      </div>
      <div id="catalogGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </section>

    <!-- Player / Vista de curso -->
    <section id="player" class="mt-12 hidden-el">
      <div class="grid lg:grid-cols-3 gap-6">
        <div class="lg:col-span-2 card">
          <div class="p-5 border-b border-gray-100 flex items-center justify-between">
            <div>
              <h3 id="courseTitle" class="text-xl font-bold">Curso</h3>
              <p id="courseSubtitle" class="text-sm text-gray-600">Descripción del curso</p>
            </div>
            <div class="flex items-center gap-2">
              <span id="courseChip" class="chip">Novato</span>
              <button class="btn btn-soft text-sm" id="backToCatalog">Volver</button>
            </div>
          </div>
          <div class="p-5">
            <div class="aspect-video bg-gray-100 rounded-xl flex items-center justify-center text-gray-500" id="videoPane">Selecciona una lección</div>
            <div class="mt-4">
              <h4 class="font-semibold">Contenido</h4>
              <ol id="lessonList" class="mt-2 space-y-2"></ol>
            </div>
          </div>
        </div>
        <aside class="card p-5">
          <h4 class="font-semibold">Tu progreso</h4>
          <div class="mt-2 w-full bg-gray-100 rounded-full h-2">
            <div id="progressBar" class="bg-blue-600 h-2 rounded-full" style="width:0%"></div>
          </div>
          <p id="progressText" class="text-sm text-gray-600 mt-2">0% completado</p>
          <div class="mt-4 space-y-2">
            <button class="btn btn-primary w-full" id="btnQuiz">Presentar evaluación</button>
            <button class="btn btn-soft w-full" id="btnCert">Descargar certificado</button>
            <button class="btn btn-soft w-full" id="btnExport">Exportar avance (JSON)</button>
          </div>
        </aside>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="py-10 border-t border-gray-200 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-sm text-gray-600 flex flex-col md:flex-row items-center justify-between gap-3">
      <p>© <span id="year"></span> Mi LMS. Plantilla gratuita sin backend.</p>
      <div class="space-x-3">
        <a href="#" class="hover:text-gray-900">Privacidad</a>
        <a href="#" class="hover:text-gray-900">Términos</a>
        <a href="#" class="hover:text-gray-900" id="adminLink">Admin</a>
      </div>
    </div>
  </footer>

  <!-- Modales -->
  <dialog id="authModal" class="rounded-2xl p-0 w-full max-w-md shadow-2xl">
    <form method="dialog" class="p-6 bg-white rounded-2xl">
      <h3 class="text-lg font-bold">Iniciar sesión / Registro</h3>
      <p class="text-sm text-gray-600">Se guarda solo en este navegador.</p>
      <div class="mt-4 space-y-3">
        <input id="inpName" class="w-full px-3 py-2 rounded-xl border border-gray-200" placeholder="Nombre" />
        <input id="inpEmail" class="w-full px-3 py-2 rounded-xl border border-gray-200" placeholder="Email" type="email" />
      </div>
      <div class="mt-5 flex justify-end gap-2">
        <button class="btn btn-soft" value="cancel">Cancelar</button>
        <button class="btn btn-primary" id="saveAuthBtn" value="default">Guardar</button>
      </div>
    </form>
  </dialog>

  <dialog id="quizModal" class="rounded-2xl p-0 w-full max-w-2xl shadow-2xl">
    <form method="dialog" class="p-6 bg-white rounded-2xl">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-bold">Evaluación</h3>
        <button class="btn btn-soft text-sm" value="cancel">Cerrar</button>
      </div>
      <div id="quizBody" class="mt-4 space-y-5 max-h-[60vh] overflow-y-auto pr-1"></div>
      <div class="mt-5 flex justify-end gap-2">
        <button class="btn btn-primary" id="gradeQuizBtn" value="default">Calificar</button>
      </div>
    </form>
  </dialog>

  <!-- Scripts -->
  <script>
  // ======== Datos de ejemplo (puedes editar libremente) ========
  const CATEGORIES = ["Operación", "Seguridad", "Administración", "Tecnología"]; 
  const COURSES = [
    {
      id:"almacen-salud",
      title:"Jefe de Almacén en Hospital",
      category:"Operación",
      level:"Intermedio",
      cover:"https://images.unsplash.com/photo-1523246192621-3d17d79cbb53?q=80&w=1200&auto=format&fit=crop",
      short:"Buenas prácticas de almacén hospitalario, PEPS, caducidades y cadena de frío.",
      lessons:[
        { id:"l1", title:"Introducción", type:"video", src:"https://www.youtube.com/embed/dQw4w9WgXcQ" },
        { id:"l2", title:"PEPS y control de caducidades", type:"pdf", src:"https://arxiv.org/pdf/2001.00001" },
        { id:"l3", title:"Cadena de frío y registros", type:"video", src:"https://www.youtube.com/embed/ysz5S6PUM-U" },
        { id:"l4", title:"Checklist y auditoría", type:"html", src:"<h3 class='font-semibold mb-2'>Checklist</h3><ul class='list-disc ml-5'><li>Registro de temperatura</li><li>Rotación PEPS</li><li>Bitácora de recepción</li></ul>" },
      ],
      quiz:[
        { q:"¿Qué significa PEPS?", a:["Primero en Entrar, Primero en Salir","Producto en Stock"], correct:0 },
        { q:"Temperatura típica para medicamentos refrigerados:", a:["2–8 °C","10–15 °C","-20 °C"], correct:0 },
        { q:"¿Qué documento respalda la recepción?", a:["OC/Factura","Nota interna"], correct:0 }
      ]
    },
    {
      id:"seguridad-trabajo-alturas",
      title:"Seguridad en Alturas (Básico)",
      category:"Seguridad",
      level:"Básico",
      cover:"https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?q=80&w=1200&auto=format&fit=crop",
      short:"Uso de EPP, anclajes, líneas de vida y plan de rescate.",
      lessons:[
        { id:"sa1", title:"Conceptos clave", type:"html", src:"<p>Siempre usa arnés certificado y línea de vida doble.</p>" },
        { id:"sa2", title:"Equipos de protección", type:"video", src:"https://www.youtube.com/embed/ysz5S6PUM-U" },
        { id:"sa3", title:"Checklist diario", type:"html", src:"<ul class='list-disc ml-5'><li>Inspección de EPP</li><li>Verificación de anclaje</li><li>Linea de vida</li></ul>" },
      ],
      quiz:[
        { q:"El arnés debe…", a:["Reemplazarse si hay desgaste","Usarse indefinidamente"], correct:0 }
      ]
    },
  ];

  const ADMIN_EMAIL = "admin@tuempresa.com"; // Cambia esto para activar modo Admin

  // ======== Estado ========
  const $ = (sel)=>document.querySelector(sel);
  const $$ = (sel)=>Array.from(document.querySelectorAll(sel));
  const state = {
    user: null,
    view: "catalog",
    currentCourseId: null,
    progress: {}, // { [courseId]: { completed:Set(lessonId), score:number } }
  };

  const STORAGE_KEYS = {
    user: "lms_user_v1",
    progress: "lms_progress_v1"
  };

  // ======== Utilidades ========
  function saveState(){
    if(state.user) localStorage.setItem(STORAGE_KEYS.user, JSON.stringify(state.user));
    localStorage.setItem(STORAGE_KEYS.progress, JSON.stringify(state.progress));
  }
  function loadState(){
    try{ state.user = JSON.parse(localStorage.getItem(STORAGE_KEYS.user)||"null"); }catch{ state.user=null; }
    try{ state.progress = JSON.parse(localStorage.getItem(STORAGE_KEYS.progress)||"{}"); }catch{ state.progress={}; }
    if(state.user){ $('#loginBtnText').textContent = state.user.name; $('#demoUser').textContent = state.user.name; }
  }

  function formatPct(n){ return `${Math.round(n*100)}%`; }

  // ======== Render catálogo ========
  function initFilters(){
    const sel = $('#filterSelect');
    CATEGORIES.forEach(c=>{
      const opt = document.createElement('option'); opt.value = c; opt.textContent = c; sel.appendChild(opt);
    });
  }

  function courseCard(course){
    const enrolled = !!(state.user && state.progress[state.user.email] && state.progress[state.user.email][course.id]);
    return `<article class="card overflow-hidden flex flex-col">
      <img src="${course.cover}" alt="${course.title}" class="h-40 w-full object-cover">
      <div class="p-4 flex-1 flex flex-col">
        <div class="flex items-center justify-between">
          <h3 class="font-bold">${course.title}</h3>
          <span class="chip">${course.level}</span>
        </div>
        <p class="text-sm text-gray-600 mt-1">${course.short}</p>
        <div class="mt-3 text-xs text-gray-500">${course.category}</div>
        <div class="mt-4 flex gap-2">
          <button class="btn btn-primary flex-1" data-enroll="${course.id}">${enrolled? 'Continuar' : 'Matricularse'}</button>
          <button class="btn btn-soft" data-preview="${course.id}">Vista previa</button>
        </div>
      </div>
    </article>`;
  }

  function renderCatalog(){
    const q = $('#searchInput').value.toLowerCase();
    const f = $('#filterSelect').value;
    const list = COURSES.filter(c=>(!f||c.category===f) && (!q|| (c.title.toLowerCase().includes(q) || c.short.toLowerCase().includes(q))));
    $('#catalogGrid').innerHTML = list.map(courseCard).join("");
    // Bind buttons
    $$('[data-enroll]').forEach(btn=>btn.addEventListener('click',()=>handleEnroll(btn.dataset.enroll)));
    $$('[data-preview]').forEach(btn=>btn.addEventListener('click',()=>openCourse(btn.dataset.preview)));
  }

  // ======== Enrolamiento y progreso ========
  function requireUser(){
    if(!state.user){ $('#authModal').showModal(); return false; }
    return true;
  }

  function handleEnroll(courseId){
    if(!requireUser()) return;
    const ukey = state.user.email;
    state.progress[ukey] = state.progress[ukey] || {};
    state.progress[ukey][courseId] = state.progress[ukey][courseId] || { completed:[], score:null };
    saveState();
    openCourse(courseId);
  }

  function openCourse(courseId){
    const course = COURSES.find(c=>c.id===courseId);
    if(!course) return;
    state.currentCourseId = courseId;
    state.view = 'player';
    $('#catalogo').classList.add('hidden-el');
    $('#player').classList.remove('hidden-el');

    $('#courseTitle').textContent = course.title;
    $('#courseSubtitle').textContent = course.short;
    $('#courseChip').textContent = course.level;

    renderLessons();
    recalcProgress();
  }

  function renderLessons(){
    const course = COURSES.find(c=>c.id===state.currentCourseId);
    const ukey = state.user?.email;
    const completed = (ukey && state.progress[ukey] && state.progress[ukey][course.id]) ? new Set(state.progress[ukey][course.id].completed) : new Set();

    $('#lessonList').innerHTML = course.lessons.map(ls=>{
      const done = completed.has(ls.id);
      return `<li class="p-3 rounded-xl border ${done? 'border-green-200 bg-green-50':'border-gray-200 bg-white'} flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span>${done?'✔️':'📘'}</span>
          <button class="text-left font-medium hover:underline" data-open-lesson="${ls.id}">${ls.title}</button>
        </div>
        <div class="flex items-center gap-2">
          <button class="btn btn-soft text-xs" data-mark-done="${ls.id}">${done? 'Reabrir':'Marcar listo'}</button>
        </div>
      </li>`;
    }).join('');

    $$('[data-open-lesson]').forEach(b=>b.addEventListener('click',()=>openLesson(b.dataset.openLesson)));
    $$('[data-mark-done]').forEach(b=>b.addEventListener('click',()=>toggleDone(b.dataset.markDone)));
  }

  function openLesson(lessonId){
    const course = COURSES.find(c=>c.id===state.currentCourseId);
    const ls = course.lessons.find(l=>l.id===lessonId);
    if(!ls) return;
    if(ls.type==='video'){
      $('#videoPane').innerHTML = `<iframe class="w-full h-full rounded-xl" src="${ls.src}" title="Video" allowfullscreen></iframe>`;
    } else if(ls.type==='pdf'){
      $('#videoPane').innerHTML = `<iframe class="w-full h-full rounded-xl" src="${ls.src}"></iframe>`;
    } else if(ls.type==='html'){
      $('#videoPane').innerHTML = `<div class="p-4">${ls.src}</div>`;
    }
  }

  function toggleDone(lessonId){
    if(!requireUser()) return;
    const ukey = state.user.email;
    state.progress[ukey] = state.progress[ukey] || {};
    state.progress[ukey][state.currentCourseId] = state.progress[ukey][state.currentCourseId] || { completed:[], score:null };
    const arr = state.progress[ukey][state.currentCourseId].completed;
    const idx = arr.indexOf(lessonId);
    if(idx>=0) arr.splice(idx,1); else arr.push(lessonId);
    saveState();
    renderLessons();
    recalcProgress();
  }

  function recalcProgress(){
    const course = COURSES.find(c=>c.id===state.currentCourseId);
    const ukey = state.user?.email;
    const completed = (ukey && state.progress[ukey] && state.progress[ukey][course.id]) ? state.progress[ukey][course.id].completed.length : 0;
    const pct = (completed / course.lessons.length) || 0;
    $('#progressBar').style.width = formatPct(pct);
    $('#progressText').textContent = `${formatPct(pct)} completado`;
  }

  // ======== Quiz ========
  function openQuiz(){
    const course = COURSES.find(c=>c.id===state.currentCourseId);
    const body = $('#quizBody');
    body.innerHTML = course.quiz.map((it,idx)=>{
      return `<div>
        <div class="font-medium">${idx+1}. ${it.q}</div>
        <div class="mt-2 space-y-1">${it.a.map((op,i)=>`<label class="flex items-center gap-2 text-sm"><input type="radio" name="q${idx}" value="${i}"> ${op}</label>`).join('')}</div>
      </div>`;
    }).join('');
    $('#quizModal').showModal();
  }

  function gradeQuiz(){
    const course = COURSES.find(c=>c.id===state.currentCourseId);
    let score = 0;
    course.quiz.forEach((it,idx)=>{
      const sel = document.querySelector(`input[name=q${idx}]:checked`);
      if(sel && Number(sel.value)===it.correct) score++;
    });
    const pct = Math.round((score / course.quiz.length) * 100);
    if(!requireUser()) return;
    const ukey = state.user.email;
    state.progress[ukey] = state.progress[ukey] || {};
    state.progress[ukey][course.id] = state.progress[ukey][course.id] || { completed:[], score:null };
    state.progress[ukey][course.id].score = pct;
    saveState();
    alert(`Resultado: ${pct}% (${score}/${course.quiz.length})`);
  }

  function downloadCert(){
    if(!requireUser()) return;
    const course = COURSES.find(c=>c.id===state.currentCourseId);
    const u = state.user;
    const ukey = u.email;
    const score = state.progress?.[ukey]?.[course.id]?.score ?? null;
    const today = new Date().toLocaleDateString('es-MX',{year:'numeric',month:'long',day:'numeric'});
    const html = `<!doctype html><html><head><meta charset='utf-8'><title>Certificado</title>
      <style>body{font-family:Inter,Arial,Helvetica,sans-serif;display:flex;align-items:center;justify-content:center;min-height:100vh;background:#f8fafc;margin:0}
      .cert{width:900px;aspect-ratio:1.4/1; background:white; border:8px solid #e5e7eb; box-shadow:0 20px 60px rgba(0,0,0,.1); padding:48px}
      h1{margin:0;color:#111827;font-size:40px}
      h2{margin:0;color:#2563eb;font-size:28px}
      p{color:#374151}
      .line{height:1px;background:#e5e7eb;margin:24px 0}
      .row{display:flex;justify-content:space-between;align-items:center;margin-top:24px}
      .sig{border-top:2px solid #111827;padding-top:6px}
      </style></head><body>
      <div class='cert'>
        <h1>Certificado de Finalización</h1>
        <div class='line'></div>
        <p>Otorgado a</p>
        <h2>${u.name}</h2>
        <p>por completar el curso</p>
        <h2>“${course.title}”</h2>
        ${score!==null? `<p>Puntaje obtenido en evaluación: <strong>${score}%</strong></p>`: `<p style='color:#9ca3af'>*Presenta la evaluación para mostrar el puntaje</p>`}
        <div class='row'>
          <div>
            <div class='sig'>Director Académico</div>
          </div>
          <div>
            <div class='sig'>${today}</div>
          </div>
        </div>
      </div>
      <script>window.print()</script>
    </body></html>`;
    const w = window.open('', '_blank');
    w.document.write(html); w.document.close();
  }

  // ======== Export ========
  function exportProgress(){
    const data = {
      user: state.user,
      progress: state.progress[state.user?.email || ''] || {}
    };
    const blob = new Blob([JSON.stringify(data,null,2)], {type:'application/json'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = `progreso_${(state.user?.email||'anon')}.json`;
    a.click(); URL.revokeObjectURL(url);
  }

  // ======== Admin ========
  function openAdmin(){
    if(!state.user || state.user.email!==ADMIN_EMAIL){
      alert("Acceso restringido. Cambia ADMIN_EMAIL en el código."); return;
    }
    const ukey = state.user.email;
    const userCourses = state.progress[ukey] || {};
    const rows = Object.entries(userCourses).map(([cid,info])=>{
      const c = COURSES.find(x=>x.id===cid);
      const done = (info.completed||[]).length;
      return `• ${c?.title||cid}: ${done} lecciones, score ${info.score??'-'}%`;
    }).join('\n');
    alert(`Resumen de ${state.user.name}:\n${rows || 'Sin cursos'}`);
  }

  // ======== Eventos UI ========
  function bindUI(){
    $('#year').textContent = new Date().getFullYear();
    $('#catalogBtn').addEventListener('click',()=>{ state.view='catalog'; $('#player').classList.add('hidden-el'); $('#catalogo').classList.remove('hidden-el'); });
    $('#misCursosBtn').addEventListener('click',()=>{ if(!requireUser()) return; const has=state.progress[state.user.email]||{}; const first=Object.keys(has)[0]; if(first) openCourse(first); else alert('Aún no estás matriculado. Elige un curso del catálogo.'); });
    $('#loginBtn').addEventListener('click',()=>$('#authModal').showModal());
    $('#saveAuthBtn').addEventListener('click', (e)=>{ e.preventDefault(); const name=$('#inpName').value.trim(); const email=$('#inpEmail').value.trim(); if(!name||!email){ alert('Completa nombre y email'); return; } state.user={name,email}; saveState(); $('#loginBtnText').textContent=name; $('#demoUser').textContent = name; $('#authModal').close(); });
    $('#ctaComenzarBtn').addEventListener('click',()=>document.location.hash='#catalogo');
    $('#searchInput').addEventListener('input', renderCatalog);
    $('#filterSelect').addEventListener('change', renderCatalog);
    $('#backToCatalog').addEventListener('click',()=>{ state.view='catalog'; $('#player').classList.add('hidden-el'); $('#catalogo').classList.remove('hidden-el'); });
    $('#btnQuiz').addEventListener('click', openQuiz);
    $('#gradeQuizBtn').addEventListener('click', (e)=>{ e.preventDefault(); gradeQuiz(); $('#quizModal').close(); });
    $('#btnCert').addEventListener('click', downloadCert);
    $('#btnExport').addEventListener('click', exportProgress);
    $('#adminLink').addEventListener('click', (e)=>{ e.preventDefault(); openAdmin(); });
  }

  // ======== Init ========
  (function(){
    loadState();
    initFilters();
    renderCatalog();
    bindUI();
    // Hash scroll helper
    if(location.hash==="#catalogo"){ document.getElementById('catalogo').scrollIntoView({behavior:'smooth'}); }
  })();
  </script>
</body>
</html>
