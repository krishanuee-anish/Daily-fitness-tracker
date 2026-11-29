# Daily-fitness-tracker
Daily Fitness Tracker and weight-loss Journey 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#172554">
<link rel="manifest" href="./manifest.webmanifest">
<link rel="apple-touch-icon" href="./icon-192.png">
<title>Daily Fitness Tracker</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f1f5f9;color:#172033;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{background:#172554;color:white;padding:25px 20px 28px;border-radius:0 0 24px 24px}
header h1{margin:0 0 8px;font-size:25px}
header p{margin:0;color:#dbeafe}
main{max-width:620px;margin:auto;padding:18px}
.card{background:white;border-radius:18px;padding:18px;margin-bottom:16px;box-shadow:0 3px 14px #0f172a0c}
h2{font-size:18px;margin:0 0 15px}
.date{font-size:15px;font-weight:600;color:#bfdbfe}
label{display:block;font-size:14px;font-weight:600;margin:13px 0 6px}
input{width:100%;padding:13px;border:1px solid #cbd5e1;border-radius:10px;font-size:17px;background:white;color:#172033}
button{border:0;border-radius:11px;padding:13px 16px;font-size:15px;font-weight:700;cursor:pointer}
.primary{background:#2563eb;color:white;width:100%;margin-top:17px}
.secondary{background:#e2e8f0;color:#172033}
.danger{background:#fee2e2;color:#991b1b}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.stat{background:#eff6ff;border-radius:13px;padding:14px}
.stat small{color:#475569}
.stat strong{display:block;font-size:23px;margin-top:5px}
.muted{color:#64748b;font-size:13px;line-height:1.5}
.result{background:#ecfdf5;padding:13px;border-radius:12px;margin-top:13px;color:#065f46}
.record{border-top:1px solid #e2e8f0;padding:13px 0}
.record:first-child{border-top:0}
.record strong{display:block;margin-bottom:5px}
.record-actions{display:flex;gap:8px;margin-top:9px}
.record-actions button{padding:8px 11px;font-size:13px}
.actions{display:flex;gap:9px;flex-wrap:wrap}
.actions button{flex:1}
footer{text-align:center;color:#64748b;font-size:12px;padding:10px 20px 30px}
</style>
</head>
  <script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("./sw.js");
  });
}
</script>
<body>
<header>
  <h1>My Daily Fitness</h1>
  <div class="date" id="today"></div>
  <p>Track your activity and progress every day.</p>
</header>
<main>
  <section class="card">
    <h2>Today's activity</h2>
    <div class="stats">
      <div class="stat"><small>Weight</small><strong id="weightStat">— kg</strong></div>
      <div class="stat"><small>Calories burned</small><strong id="calorieStat">— kcal</strong></div>
      <div class="stat"><small>Treadmill time</small><strong id="timeStat">— min</strong></div>
      <div class="stat"><small>Distance</small><strong id="distanceStat">— km</strong></div>
    </div>
  </section>
  <section class="card">
    <h2>Enter today's details</h2>
    <form id="fitnessForm">
      <label for="weight">Body weight (kg)</label>
      <input id="weight" type="number" min="1" max="500" step="0.1" placeholder="e.g. 70" required>
      <label for="minutes">Treadmill time (minutes)</label>
      <input id="minutes" type="number" min="0" max="1440" step="1" placeholder="e.g. 30" required>
      <label for="distance">Treadmill distance (km)</label>
      <input id="distance" type="number" min="0" max="500" step="0.01" placeholder="e.g. 3.5" required>
      <div class="result" id="estimate">Estimated calories will appear here.</div>
      <p class="muted">Calorie estimate assumes a flat treadmill (0% incline). It is an approximate estimate, not a medical measurement.</p>
      <button class="primary" type="submit">Save today's activity</button>
    </form>
  </section>
  <section class="card">
    <h2>Progress summary</h2>
    <div class="stats">
      <div class="stat"><small>Total workout time</small><strong id="totalTime">0 min</strong></div>
      <div class="stat"><small>Total distance</small><strong id="totalDistance">0 km</strong></div>
      <div class="stat"><small>Total calories</small><strong id="totalCalories">0 kcal</strong></div>
      <div class="stat"><small>Days recorded</small><strong id="totalDays">0</strong></div>
    </div>
  </section>
  <section class="card">
    <h2>Daily history</h2>
    <div id="history" class="muted">No activity saved yet.</div>
  </section>
  <section class="card">
    <h2>Backup your records</h2>
    <div class="actions">
      <button class="secondary" id="exportBtn" type="button">Export CSV</button>
      <button class="secondary" id="backupBtn" type="button">Backup data</button>
    </div>
    <label for="restoreFile">Restore a previous backup</label>
    <input id="restoreFile" type="file" accept=".json,application/json">
    <p class="muted">Your records are stored in this browser on this device. Export or back them up regularly so you don't lose them.</p>
  </section>
</main>
<footer>Made for your daily fitness journey.</footer>
<script>
const $ = id => document.getElementById(id);
const STORAGE_KEY = "dailyFitnessTracker_v1";
let records = [];
try {
  records = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
  if (!Array.isArray(records)) records = [];
} catch(e) { records = []; }

function localDateKey(date = new Date()) {
  const y = date.getFullYear();
  const m = String(date.getMonth()+1).padStart(2,"0");
  const d = String(date.getDate()).padStart(2,"0");
  return `${y}-${m}-${d}`;
}
function prettyDate(key) {
  return new Date(key+"T12:00:00").toLocaleDateString(undefined,
    {weekday:"short",year:"numeric",month:"short",day:"numeric"});
}
function saveStorage() {
  localStorage.setItem(STORAGE_KEY,JSON.stringify(records));
}
function estimateCalories(weight,minutes,distance) {
  if (!weight || !minutes || !distance) return 0;
  const speed = distance / (minutes/60);
  let met;
  if (speed < 3.2) met = 2.8;
  else if (speed < 4.8) met = 3.5;
  else if (speed < 6.4) met = 5.0;
  else if (speed < 8.0) met = 7.0;
  else if (speed < 9.7) met = 8.3;
  else if (speed < 11.3) met = 9.8;
  else met = 11.5;
  return Math.round(met * 3.5 * weight / 200 * minutes);
}
function currentRecord() {
  return records.find(r=>r.date===localDateKey());
}
function render() {
  $("today").textContent = new Date().toLocaleDateString(undefined,
    {weekday:"long",year:"numeric",month:"long",day:"numeric"});
  const today = currentRecord();
  $("weightStat").textContent = today ? today.weight+" kg" : "— kg";
  $("calorieStat").textContent = today ? today.calories+" kcal" : "— kcal";
  $("timeStat").textContent = today ? today.minutes+" min" : "— min";
  $("distanceStat").textContent = today ? today.distance+" km" : "— km";
  const totalTime = records.reduce((s,r)=>s+r.minutes,0);
  const totalDistance = records.reduce((s,r)=>s+r.distance,0);
  const totalCalories = records.reduce((s,r)=>s+r.calories,0);
  $("totalTime").textContent = totalTime+" min";
  $("totalDistance").textContent = totalDistance.toFixed(2)+" km";
  $("totalCalories").textContent = totalCalories+" kcal";
  $("totalDays").textContent = records.length;
  const sorted = [...records].sort((a,b)=>b.date.localeCompare(a.date));
  $("history").innerHTML = sorted.length ? sorted.map(r=>`
    <div class="record">
      <strong>${prettyDate(r.date)}</strong>
      <div>${r.weight} kg · ${r.minutes} min · ${r.distance} km</div>
      <div>${r.calories} estimated kcal</div>
      <div class="record-actions">
        <button class="secondary" onclick="editRecord('${r.date}')">Edit</button>
        <button class="danger" onclick="deleteRecord('${r.date}')">Delete</button>
      </div>
    </div>`).join("") : "No activity saved yet.";
}
function updateEstimate() {
  const w = Number($("weight").value);
  const m = Number($("minutes").value);
  const d = Number($("distance").value);
  if (w>0 && m>0 && d>0) {
    $("estimate").textContent = "Estimated calorie burn: "+estimateCalories(w,m,d)+" kcal";
  } else {
    $("estimate").textContent = "Enter weight, time and distance to estimate calories.";
  }
}
["weight","minutes","distance"].forEach(id=>$(id).addEventListener("input",updateEstimate));
$("fitnessForm").addEventListener("submit",e=>{
  e.preventDefault();
  const weight=Number($("weight").value);
  const minutes=Number($("minutes").value);
  const distance=Number($("distance").value);
  if (!(weight>0) || minutes<0 || distance<0) {
    alert("Please enter valid values."); return;
  }
  const date=localDateKey();
  const calories=estimateCalories(weight,minutes,distance);
  const item={date,weight,minutes,distance,calories};
  const index=records.findIndex(r=>r.date===date);
  if(index>=0) records[index]=item;
  else records.push(item);
  saveStorage();render();
  alert("Today's activity has been saved!");
});
window.editRecord=date=>{
  const r=records.find(x=>x.date===date);
  if(!r)return;
  if(date!==localDateKey()){
    alert("You can view past records here. Editing is available for today's entry.");
    return;
  }
  $("weight").value=r.weight;
  $("minutes").value=r.minutes;
  $("distance").value=r.distance;
  updateEstimate();
  window.scrollTo({top:0,behavior:"smooth"});
};
window.deleteRecord=date=>{
  if(!confirm("Delete this day's record?"))return;
  records=records.filter(r=>r.date!==date);
  saveStorage();render();
};
$("exportBtn").addEventListener("click",()=>{
  const rows=[["Date","Weight (kg)","Treadmill time (min)","Distance (km)","Estimated calories (kcal)"],
    ...records.map(r=>[r.date,r.weight,r.minutes,r.distance,r.calories])];
  downloadFile("fitness-records.csv",rows.map(row=>row.join(",")).join("\n"),"text/csv");
});
$("backupBtn").addEventListener("click",()=>{
  downloadFile("fitness-backup.json",JSON.stringify(records,null,2),"application/json");
});
function downloadFile(name,content,type){
  const blob=new Blob([content],{type});
  const url=URL.createObjectURL(blob);
  const a=document.createElement("a");
  a.href=url;a.download=name;a.click();
  URL.revokeObjectURL(url);
}
$("restoreFile").addEventListener("change",async e=>{
  const file=e.target.files[0];if(!file)return;
  try{
    const data=JSON.parse(await file.text());
    if(!Array.isArray(data)||!data.every(r=>r.date&&Number.isFinite(r.weight)&&Number.isFinite(r.minutes)&&Number.isFinite(r.distance)&&Number.isFinite(r.calories)))throw Error();
    if(!confirm("Restore this backup? It will replace the records currently on this device."))return;
    records=data;saveStorage();render();alert("Backup restored.");
  }catch(err){alert("That backup file is not valid.");}
  e.target.value="";
});
render();
</script>
</body>
</html>
