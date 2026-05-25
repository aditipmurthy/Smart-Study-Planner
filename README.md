<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Smart Study Planner</title>

  <style>
    :root{
      --bg:#0f172a;
      --card:#111827;
      --accent:#7c3aed;
      --accent2:#06b6d4;
      --text:#f3f4f6;
      --muted:#94a3b8;
      --success:#10b981;
      --danger:#ef4444;
    }

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
    }

    body{
      font-family:Arial, Helvetica, sans-serif;
      background:linear-gradient(180deg,#020617,#0f172a);
      color:var(--text);
      min-height:100vh;
      padding:20px;
    }

    .container{
      max-width:1200px;
      margin:auto;
    }

    header{
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:20px;
      flex-wrap:wrap;
      margin-bottom:20px;
    }

    .brand{
      display:flex;
      align-items:center;
      gap:15px;
    }

    .logo{
      width:60px;
      height:60px;
      border-radius:12px;
      background:linear-gradient(135deg,var(--accent),var(--accent2));
      display:flex;
      align-items:center;
      justify-content:center;
      font-size:24px;
      font-weight:bold;
    }

    h1{
      font-size:28px;
    }

    .lead{
      color:var(--muted);
      font-size:14px;
      margin-top:4px;
    }

    .header-buttons{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
    }

    .main{
      display:grid;
      grid-template-columns:350px 1fr;
      gap:20px;
    }

    .panel{
      background:rgba(255,255,255,0.03);
      border:1px solid rgba(255,255,255,0.08);
      border-radius:16px;
      padding:20px;
      backdrop-filter:blur(10px);
    }

    label{
      display:block;
      margin-top:15px;
      margin-bottom:6px;
      color:var(--muted);
      font-size:14px;
    }

    input,
    textarea,
    select{
      width:100%;
      padding:12px;
      border:none;
      border-radius:10px;
      background:#1e293b;
      color:white;
      outline:none;
    }

    textarea{
      resize:vertical;
      min-height:80px;
    }

    .row{
      display:flex;
      gap:10px;
    }

    .btn{
      border:none;
      cursor:pointer;
      padding:12px 14px;
      border-radius:10px;
      background:var(--accent);
      color:white;
      font-weight:bold;
      transition:0.3s;
    }

    .btn:hover{
      opacity:0.9;
      transform:translateY(-1px);
    }

    .btn.secondary{
      background:transparent;
      border:1px solid rgba(255,255,255,0.15);
    }

    .actions{
      display:flex;
      gap:10px;
      margin-top:20px;
      flex-wrap:wrap;
    }

    .tasks-list{
      display:flex;
      flex-direction:column;
      gap:15px;
    }

    .task{
      background:rgba(255,255,255,0.03);
      border:1px solid rgba(255,255,255,0.08);
      border-radius:14px;
      padding:18px;
    }

    .task h3{
      margin-bottom:8px;
    }

    .meta{
      color:var(--muted);
      font-size:14px;
      margin-bottom:10px;
    }

    .pill-container{
      display:flex;
      gap:8px;
      flex-wrap:wrap;
      margin-bottom:12px;
    }

    .pill{
      background:rgba(255,255,255,0.08);
      padding:6px 10px;
      border-radius:999px;
      font-size:12px;
    }

    .progress{
      width:100%;
      height:10px;
      background:#1e293b;
      border-radius:999px;
      overflow:hidden;
      margin-top:10px;
    }

    .progress-bar{
      height:100%;
      background:linear-gradient(90deg,var(--success),var(--accent2));
    }

    .task-buttons{
      display:flex;
      gap:10px;
      margin-top:15px;
    }

    .stats{
      margin-top:20px;
      display:grid;
      grid-template-columns:repeat(3,1fr);
      gap:15px;
    }

    .stat-card{
      background:rgba(255,255,255,0.03);
      border-radius:14px;
      padding:15px;
      text-align:center;
    }

    .stat-card h2{
      margin-top:10px;
      color:var(--accent2);
    }

    footer{
      margin-top:30px;
      text-align:center;
      color:var(--muted);
      font-size:14px;
    }

    @media(max-width:900px){
      .main{
        grid-template-columns:1fr;
      }

      .stats{
        grid-template-columns:1fr;
      }
    }
  </style>
</head>

<body>

<div class="container">

  <header>
    <div class="brand">
      <div class="logo">SS</div>

      <div>
        <h1>Smart Study Planner</h1>
        <p class="lead">
          Create, track and manage your study tasks efficiently.
        </p>
      </div>
    </div>

    <div class="header-buttons">
      <button class="btn secondary" id="notifyBtn">
        Enable Notifications
      </button>

      <button class="btn" id="exportBtn">
        Export JSON
      </button>

      <button class="btn secondary" id="importBtn">
        Import
      </button>

      <input
        type="file"
        id="fileInput"
        accept="application/json"
        hidden
      />
    </div>
  </header>

  <div class="main">

    <!-- LEFT PANEL -->
    <div class="panel">

      <h2>Create / Edit Task</h2>

      <label>Task Title</label>
      <input
        type="text"
        id="title"
        placeholder="Study Physics Chapter"
      >

      <label>Subject</label>
      <input
        type="text"
        id="subject"
        placeholder="Physics / Math / Chemistry"
      >

      <label>Date & Time</label>

      <div class="row">
        <input type="date" id="date">
        <input type="time" id="time">
      </div>

      <label>Duration (minutes)</label>
      <input
        type="number"
        id="duration"
        value="60"
      >

      <label>Priority</label>

      <select id="priority">
        <option value="Low">Low</option>
        <option value="Medium" selected>Medium</option>
        <option value="High">High</option>
      </select>

      <label>Notes</label>

      <textarea
        id="notes"
        placeholder="Write study goals or notes..."
      ></textarea>

      <label>Progress</label>

      <div class="row">
        <input
          type="range"
          id="progress"
          min="0"
          max="100"
          value="0"
        >

        <div id="progressText">0%</div>
      </div>

      <div class="actions">
        <button class="btn" id="saveTask">
          Save Task
        </button>

        <button class="btn secondary" id="clearForm">
          Clear
        </button>
      </div>

      <div class="actions">
        <button class="btn secondary" id="clearAll">
          Delete All
        </button>

        <button class="btn" id="sampleTasks">
          Add Sample Tasks
        </button>
      </div>

      <div class="stats">

        <div class="stat-card">
          <p>Total Tasks</p>
          <h2 id="totalTasks">0</h2>
        </div>

        <div class="stat-card">
          <p>Completed</p>
          <h2 id="completedTasks">0</h2>
        </div>

        <div class="stat-card">
          <p>Pending</p>
          <h2 id="pendingTasks">0</h2>
        </div>

      </div>

    </div>

    <!-- RIGHT PANEL -->
    <div>

      <div class="tasks-list" id="tasksList">

      </div>

    </div>

  </div>

  <footer>
    Smart Study Planner © 2025
  </footer>

</div>

<script>

  const titleInput = document.getElementById("title");
  const subjectInput = document.getElementById("subject");
  const dateInput = document.getElementById("date");
  const timeInput = document.getElementById("time");
  const durationInput = document.getElementById("duration");
  const priorityInput = document.getElementById("priority");
  const notesInput = document.getElementById("notes");
  const progressInput = document.getElementById("progress");
  const progressText = document.getElementById("progressText");

  const saveTaskBtn = document.getElementById("saveTask");
  const clearFormBtn = document.getElementById("clearForm");
  const clearAllBtn = document.getElementById("clearAll");
  const sampleTasksBtn = document.getElementById("sampleTasks");

  const tasksList = document.getElementById("tasksList");

  const totalTasksEl = document.getElementById("totalTasks");
  const completedTasksEl = document.getElementById("completedTasks");
  const pendingTasksEl = document.getElementById("pendingTasks");

  const exportBtn = document.getElementById("exportBtn");
  const importBtn = document.getElementById("importBtn");
  const fileInput = document.getElementById("fileInput");

  let tasks = JSON.parse(localStorage.getItem("study_tasks")) || [];
  let editIndex = null;

  progressInput.addEventListener("input", () => {
    progressText.textContent = progressInput.value + "%";
  });

  function saveTasksToStorage() {
    localStorage.setItem("study_tasks", JSON.stringify(tasks));
  }

  function clearForm() {
    titleInput.value = "";
    subjectInput.value = "";
    dateInput.value = "";
    timeInput.value = "";
    durationInput.value = 60;
    priorityInput.value = "Medium";
    notesInput.value = "";
    progressInput.value = 0;
    progressText.textContent = "0%";
    editIndex = null;
  }

  function renderTasks() {

    tasksList.innerHTML = "";

    if(tasks.length === 0){
      tasksList.innerHTML = `
        <div class="panel">
          <h3>No tasks available</h3>
          <p>Add a task to get started.</p>
        </div>
      `;
    }

    tasks.forEach((task,index)=>{

      const taskDiv = document.createElement("div");
      taskDiv.className = "task";

      taskDiv.innerHTML = `
        <h3>${task.title}</h3>

        <div class="meta">
          ${task.subject}
        </div>

        <div class="pill-container">
          <div class="pill">${task.priority}</div>
          <div class="pill">${task.duration} mins</div>
          <div class="pill">${task.date || "No Date"}</div>
        </div>

        <p>${task.notes}</p>

        <div class="progress">
          <div
            class="progress-bar"
            style="width:${task.progress}%"
          ></div>
        </div>

        <small>${task.progress}% Completed</small>

        <div class="task-buttons">
          <button class="btn edit-btn">
            Edit
          </button>

          <button class="btn secondary delete-btn">
            Delete
          </button>
        </div>
      `;

      taskDiv.querySelector(".edit-btn")
      .addEventListener("click", ()=>{

        loadTask(index);

      });

      taskDiv.querySelector(".delete-btn")
      .addEventListener("click", ()=>{

        deleteTask(index);

      });

      tasksList.appendChild(taskDiv);

    });

    updateStats();

  }

  function updateStats(){

    const total = tasks.length;

    const completed = tasks.filter(
      task => Number(task.progress) === 100
    ).length;

    const pending = total - completed;

    totalTasksEl.textContent = total;
    completedTasksEl.textContent = completed;
    pendingTasksEl.textContent = pending;

  }

  function loadTask(index){

    const task = tasks[index];

    titleInput.value = task.title;
    subjectInput.value = task.subject;
    dateInput.value = task.date;
    timeInput.value = task.time;
    durationInput.value = task.duration;
    priorityInput.value = task.priority;
    notesInput.value = task.notes;
    progressInput.value = task.progress;

    progressText.textContent =
      task.progress + "%";

    editIndex = index;

  }

  function deleteTask(index){

    if(confirm("Delete this task?")){

      tasks.splice(index,1);

      saveTasksToStorage();
      renderTasks();

    }

  }

  saveTaskBtn.addEventListener("click", ()=>{

    const task = {

      title:titleInput.value.trim(),
      subject:subjectInput.value.trim(),
      date:dateInput.value,
      time:timeInput.value,
      duration:durationInput.value,
      priority:priorityInput.value,
      notes:notesInput.value.trim(),
      progress:progressInput.value

    };

    if(task.title === ""){

      alert("Please enter a task title.");
      return;

    }

    if(editIndex !== null){

      tasks[editIndex] = task;

    }else{

      tasks.push(task);

    }

    saveTasksToStorage();
    renderTasks();
    clearForm();

  });

  clearFormBtn.addEventListener("click", clearForm);

  clearAllBtn.addEventListener("click", ()=>{

    if(confirm("Delete all tasks?")){

      tasks = [];

      saveTasksToStorage();
      renderTasks();

    }

  });

  sampleTasksBtn.addEventListener("click", ()=>{

    const sample = [

      {
        title:"Study Thermodynamics",
        subject:"Physics",
        date:"2025-08-10",
        time:"18:00",
        duration:90,
        priority:"High",
        notes:"Revise laws of thermodynamics.",
        progress:40
      },

      {
        title:"Practice Algebra",
        subject:"Math",
        date:"2025-08-12",
        time:"10:00",
        duration:60,
        priority:"Medium",
        notes:"Solve quadratic equations.",
        progress:70
      }

    ];

    tasks.push(...sample);

    saveTasksToStorage();
    renderTasks();

  });

  exportBtn.addEventListener("click", ()=>{

    const blob = new Blob(
      [JSON.stringify(tasks,null,2)],
      {type:"application/json"}
    );

    const url = URL.createObjectURL(blob);

    const a = document.createElement("a");

    a.href = url;
    a.download = "study_tasks.json";
    a.click();

    URL.revokeObjectURL(url);

  });

  importBtn.addEventListener("click", ()=>{

    fileInput.click();

  });

  fileInput.addEventListener("change",(e)=>{

    const file = e.target.files[0];

    if(!file) return;

    const reader = new FileReader();

    reader.onload = (event)=>{

      try{

        tasks = JSON.parse(event.target.result);

        saveTasksToStorage();
        renderTasks();

        alert("Tasks imported successfully.");

      }catch(err){

        alert("Invalid JSON file.");

      }

    };

    reader.readAsText(file);

  });

  document.getElementById("notifyBtn")
  .addEventListener("click", async ()=>{

    if(!("Notification" in window)){

      alert("Browser does not support notifications.");
      return;

    }

    const permission =
      await Notification.requestPermission();

    if(permission === "granted"){

      alert("Notifications enabled!");

    }

  });

  function checkReminders(){

    const now = new Date();

    tasks.forEach(task=>{

      if(!task.date || !task.time) return;

      const taskDate =
        new Date(`${task.date}T${task.time}`);

      const diff = taskDate - now;

      if(diff > 0 && diff < 60000){

        if(Notification.permission === "granted"){

          new Notification(
            "Study Reminder",
            {
              body:`Task: ${task.title}`
            }
          );

        }

      }

    });

  }

  setInterval(checkReminders,30000);

  renderTasks();

</script>

</body>
</html>
