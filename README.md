# Superpousse
Apprendre à jardiner en jouant
// ─── DATA ──────────────────────────────────────────────────────────────────
const VEGGIES = [
  {
    id:"carrot", emoji:"🥕", name:"Carotte",
    growDays:3, waterNeeded:2, value:10,
    seasons:["🌸","🍂"],
    tips:[
      { icon:"🌍", title:"Sol idéal", text:"La carotte aime un sol léger, sableux et profond. Elle déteste les cailloux qui la font bifurquer !" },
      { icon:"📏", title:"Espacement", text:"Semez en rangs espacés de 20 cm. Éclaircissez quand les plants font 5 cm pour que les carottes grossissent bien." },
      { icon:"💧", title:"Arrosage", text:"Arrosez régulièrement mais sans excès. Un sol trop humide fait pourrir les racines." },
      { icon:"🌟", title:"Le savais-tu ?", text:"Les carottes étaient violettes à l'origine ! La version orange fut cultivée aux Pays-Bas au XVIIe siècle." },
    ],
  },
  {
    id:"tomato", emoji:"🍅", name:"Tomate",
    growDays:5, waterNeeded:4, value:25,
    seasons:["☀️"],
    tips:[
      { icon:"☀️", title:"Plein soleil", text:"La tomate a besoin d'au moins 6h de soleil par jour. Choisissez le coin le plus ensoleillé de votre jardin !" },
      { icon:"🪵", title:"Tuteurage", text:"Installez un tuteur dès la plantation. Attachez la tige délicatement tous les 20 cm au fil de sa croissance." },
      { icon:"✂️", title:"Gourmands", text:"Supprimez les gourmands (petites pousses entre tige et branche) pour concentrer l'énergie sur les fruits." },
      { icon:"🌟", title:"Le savais-tu ?", text:"La tomate est botaniquement un fruit ! Elle fut d'abord considérée comme toxique en Europe au XVIe siècle." },
    ],
  },
  {
    id:"zucchini", emoji:"🥒", name:"Courgette",
    growDays:4, waterNeeded:3, value:15,
    seasons:["☀️"],
    tips:[
      { icon:"🌱", title:"Semis facile", text:"Semez directement en pleine terre après les dernières gelées, à 2 cm de profondeur." },
      { icon:"📐", title:"Espace vital", text:"Prévoyez 1 m² par plant ! La courgette s'étale beaucoup. Ne la serrez pas." },
      { icon:"🍽️", title:"Récolte", text:"Récoltez les courgettes petites (15-20 cm) pour plus de saveur. Une courgette oubliée devient une courge géante !" },
      { icon:"🌟", title:"Le savais-tu ?", text:"La fleur de courgette est comestible ! Elle se déguste farcie ou en beignet." },
    ],
  },
  {
    id:"lettuce", emoji:"🥬", name:"Salade",
    growDays:2, waterNeeded:2, value:8,
    seasons:["🌸","🍂"],
    tips:[
      { icon:"🌡️", title:"Fraîcheur", text:"La salade préfère les températures douces. En été, plantez-la à l'ombre partielle pour éviter qu'elle monte en graine." },
      { icon:"🔄", title:"Semis successifs", text:"Semez toutes les 2 semaines pour avoir de la salade fraîche tout au long de la saison !" },
      { icon:"✂️", title:"Récolte feuille à feuille", text:"Coupez les feuilles extérieures et laissez le cœur : la plante continuera à produire pendant des semaines." },
      { icon:"🌟", title:"Le savais-tu ?", text:"Les Égyptiens cultivaient la laitue il y a 4500 ans ! Elle était considérée comme une plante sacrée." },
    ],
  },
  {
    id:"strawberry", emoji:"🍓", name:"Fraise",
    growDays:4, waterNeeded:3, value:30,
    seasons:["🌸","☀️"],
    tips:[
      { icon:"🍂", title:"Paillage", text:"Paillez le sol autour des fraisiers avec de la paille. Cela garde l'humidité et évite que les fruits touchent la terre." },
      { icon:"🌿", title:"Stolons", text:"Supprimez les stolons (longues tiges rampantes) pour que la plante concentre son énergie sur les fruits." },
      { icon:"🌞", title:"Exposition", text:"Les fraisiers aiment le soleil mais supportent une légère ombre l'après-midi en été." },
      { icon:"🌟", title:"Le savais-tu ?", text:"La fraise n'est pas botaniquement un fruit ! Les vrais fruits sont les petits grains jaunes sur sa surface." },
    ],
  },
  {
    id:"corn", emoji:"🌽", name:"Maïs",
    growDays:6, waterNeeded:5, value:40,
    seasons:["☀️"],
    tips:[
      { icon:"📦", title:"En bloc", text:"Plantez le maïs en blocs de 4 rangs minimum, pas en rang simple. Il est pollinisé par le vent et a besoin de voisins !" },
      { icon:"💧", title:"Grand buveur", text:"Le maïs est très gourmand en eau, surtout quand les épis se forment. Arrosez copieusement à la base." },
      { icon:"🌱", title:"Sol riche", text:"Enrichissez votre sol avec du compost avant de planter. Le maïs est une plante très gourmande en nutriments." },
      { icon:"🌟", title:"Le savais-tu ?", text:"Un épi de maïs contient toujours un nombre pair de rangées de grains — en moyenne 800 grains par épi !" },
    ],
  },
];

const SEASONS = [
  { emoji:"🌸", label:"Printemps", veggies:["carrot","lettuce","strawberry"] },
  { emoji:"☀️", label:"Été",       veggies:["tomato","zucchini","corn","strawberry"] },
  { emoji:"🍂", label:"Automne",   veggies:["carrot","lettuce"] },
  { emoji:"❄️", label:"Hiver",     veggies:[] },
];
const SEASON_BG = [
  "linear-gradient(160deg,#f0fdf4,#dcfce7)",
  "linear-gradient(160deg,#fffbeb,#fef9c3)",
  "linear-gradient(160deg,#fff7ed,#ffedd5)",
  "linear-gradient(160deg,#f0f9ff,#e0f2fe)",
];
const SEASON_ACCENT = ["#16a34a","#ca8a04","#ea580c","#0284c7"];

function emptyPlot() {
  return { state:"empty", veggieId:null, waterCount:0, growProgress:0 };
}

// ─── ANIMATED HAND ────────────────────────────────────────────────────────
function HandHint({ action }) {
  const [pos, setPos] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setPos(p => (p + 1) % 100), 20);
    return () => clearInterval(id);
  }, []);
  const y = Math.sin(pos / 16) * 8;
  const icon = action === "water" ? "🚿" : action === "harvest" ? "🤚" : "👆";
  return (
    <span style={{ display:"inline-block", transform:`translateY(${y}px)`, fontSize:22, transition:"transform 0.05s" }}>
      {icon}
    </span>
  );
}

// ─── GROW INDICATOR ───────────────────────────────────────────────────────
function GrowIndicator({ progress, total, emoji }) {
  const pct = Math.round((progress / total) * 100);
  const size = 22 + Math.round((pct / 100) * 14);
  return (
    <div style={{ display:"flex", flexDirection:"column", alignItems:"center", gap:3 }}>
      <span style={{ fontSize:size, transition:"font-size 0.5s ease" }}>{emoji}</span>
      <div style={{ width:34, height:4, background:"rgba(255,255,255,0.4)", borderRadius:99 }}>
        <div style={{ height:"100%", width:`${pct}%`, background:"#fff", borderRadius:99, transition:"width 0.4s" }}/>
      </div>
    </div>
  );
}

function WaterDrops({ count, needed }) {
  return (
    <div style={{ display:"flex", gap:2, justifyContent:"center" }}>
      {Array(needed).fill(0).map((_, i) => (
        <span key={i} style={{ fontSize:9, opacity: i < count ? 1 : 0.2, transition:"opacity 0.3s" }}>💧</span>
      ))}
    </div>
  );
}

// ─── TUTORIAL ─────────────────────────────────────────────────────────────
function Tutorial({ step, onNext, accentColor }) {
  const steps = [
    { icon:"👆", title:"Choisis un légume", anim:(
      <div style={{ display:"flex", gap:10, justifyContent:"center", margin:"10px 0" }}>
        {["🥕","🍅","🥒"].map((e,i)=>(
          <div key={i} style={{ width:52,height:52,borderRadius:14,background:i===0?accentColor+"22":"#f0f0f0",border:i===0?`2.5px solid ${accentColor}`:"2px solid #ddd",display:"flex",alignItems:"center",justifyContent:"center",fontSize:26 }}>{e}</div>
        ))}
      </div>
    )},
    { icon:"🌱", title:"Plante dans la terre", anim:(
      <div style={{ display:"flex",gap:12,justifyContent:"center",margin:"10px 0",alignItems:"flex-end" }}>
        <div style={{ width:64,height:64,borderRadius:16,background:"#d4a76a",display:"flex",alignItems:"center",justifyContent:"center",fontSize:28 }}>＋</div>
        <HandHint action="plant"/>
      </div>
    )},
    { icon:"💧", title:"Arrose chaque jour", anim:(
      <div style={{ display:"flex",gap:14,justifyContent:"center",margin:"10px 0",alignItems:"center" }}>
        <div style={{ width:56,height:56,borderRadius:14,background:"#bfdbfe",border:"2.5px solid #3b82f6",display:"flex",alignItems:"center",justifyContent:"center",fontSize:28 }}>🚿</div>
        <span style={{ fontSize:20 }}>→</span>
        <div style={{ width:56,height:56,borderRadius:14,background:"#d4a76a",display:"flex",alignItems:"center",justifyContent:"center",fontSize:28 }}>🥕</div>
      </div>
    )},
    { icon:"🧺", title:"Récolte quand ça brille !", anim:(
      <div style={{ display:"flex",gap:14,justifyContent:"center",margin:"10px 0",alignItems:"center" }}>
        <div style={{ width:64,height:64,borderRadius:16,background:"linear-gradient(145deg,#bbf7d0,#86efac)",border:"2.5px solid #16a34a",display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center" }}>
          <span style={{ fontSize:28 }}>🥕</span>
          <span style={{ fontSize:9,color:"#16a34a",fontWeight:800 }}>PRÊT!</span>
        </div>
        <HandHint action="harvest"/>
      </div>
    )},
    { icon:"📖", title:"Envie d'en savoir plus ?", anim:(
      <div style={{ margin:"10px 0",background:"#f0fdf4",borderRadius:14,padding:"12px",border:"2px solid #86efac" }}>
        <div style={{ fontSize:11,color:"#16a34a",fontWeight:700,marginBottom:4 }}>💡 CONSEIL</div>
        <div style={{ fontSize:13,color:"#166534" }}>Appuie sur un légume dans la liste pour voir ses conseils de jardinage !</div>
      </div>
    )},
  ];
  const s = steps[step];
  return (
    <div style={{ position:"fixed",inset:0,background:"rgba(0,0,0,0.55)",display:"flex",alignItems:"center",justifyContent:"center",zIndex:1000,padding:20 }}>
      <div style={{ background:"white",borderRadius:24,padding:"26px 22px",maxWidth:340,width:"100%",textAlign:"center",boxShadow:"0 20px 60px rgba(0,0,0,0.3)" }}>
        <div style={{ fontSize:48,marginBottom:6 }}>{s.icon}</div>
        <h2 style={{ fontSize:19,color:"#1a1a1a",margin:"0 0 6px" }}>{s.title}</h2>
        {s.anim}
        <div style={{ display:"flex",gap:6,justifyContent:"center",margin:"10px 0" }}>
          {steps.map((_,i)=>(
            <div key={i} style={{ width:7,height:7,borderRadius:99,background:i===step?accentColor:"#ddd",transition:"background 0.3s" }}/>
          ))}
        </div>
        <button onClick={onNext} style={{ width:"100%",padding:"12px",borderRadius:13,border:"none",background:accentColor,color:"white",fontWeight:800,fontSize:15,cursor:"pointer" }}>
          {step < steps.length-1 ? "Suivant →" : "C'est parti ! 🌱"}
        </button>
      </div>
    </div>
  );
}

// ─── TIPS PANEL ───────────────────────────────────────────────────────────
function TipsPanel({ veggie, onClose, accentColor }) {
  const [activeTab, setActiveTab] = useState(0);
  if (!veggie) return null;
  return (
    <div style={{ position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",display:"flex",alignItems:"flex-end",justifyContent:"center",zIndex:900,padding:"0" }}>
      <div style={{
        background:"white", borderRadius:"24px 24px 0 0",
        width:"100%", maxWidth:480, maxHeight:"75vh",
        overflowY:"auto", padding:"20px 18px 32px",
        boxShadow:"0 -8px 40px rgba(0,0,0,0.15)",
      }}>
        {/* Handle */}
        <div style={{ width:40,height:4,borderRadius:99,background:"#e5e7eb",margin:"0 auto 16px" }}/>

        {/* Header */}
        <div style={{ display:"flex",alignItems:"center",gap:12,marginBottom:16 }}>
          <span style={{ fontSize:44 }}>{veggie.emoji}</span>
          <div>
            <div style={{ fontWeight:800,fontSize:20,color:"#1a1a1a" }}>{veggie.name}</div>
            <div style={{ display:"flex",gap:6,marginTop:3 }}>
              {veggie.seasons.map(s => (
                <span key={s} style={{ fontSize:18 }}>{s}</span>
              ))}
              <span style={{ fontSize:12,color:"#888",alignSelf:"center" }}>· 🪙 {veggie.value} pièces</span>
            </div>
          </div>
          <button onClick={onClose} style={{ marginLeft:"auto",background:"#f3f4f6",border:"none",borderRadius:10,width:34,height:34,fontSize:16,cursor:"pointer",color:"#666" }}>✕</button>
        </div>

        {/* Quick info badges */}
        <div style={{ display:"flex",gap:8,marginBottom:18 }}>
          <InfoBadge icon="⏳" label={`${veggie.growDays} jours`} color="#8b5cf6"/>
          <InfoBadge icon="💧" label={`${veggie.waterNeeded}x / jour`} color="#0284c7"/>
          <InfoBadge icon="🪙" label={`+${veggie.value} pièces`} color="#ca8a04"/>
        </div>

        {/* Tip tabs */}
        <div style={{ display:"flex",gap:6,marginBottom:14,overflowX:"auto" }}>
          {veggie.tips.map((t,i) => (
            <button key={i} onClick={() => setActiveTab(i)} style={{
              display:"flex",alignItems:"center",gap:5,
              padding:"7px 12px",borderRadius:20,border:"none",
              background: activeTab===i ? accentColor : "#f3f4f6",
              color: activeTab===i ? "white" : "#666",
              fontWeight:600,fontSize:12,cursor:"pointer",
              whiteSpace:"nowrap",flexShrink:0,
              transition:"all 0.2s",
            }}>
              <span>{t.icon}</span>
              <span>{t.title}</span>
            </button>
          ))}
        </div>

        {/* Active tip card */}
        <div style={{
          background: accentColor+"11",
          border:`2px solid ${accentColor}44`,
          borderRadius:18, padding:"18px 16px",
          transition:"all 0.3s",
        }}>
          <div style={{ fontSize:36,marginBottom:8 }}>{veggie.tips[activeTab].icon}</div>
          <div style={{ fontWeight:800,fontSize:16,color:"#1a1a1a",marginBottom:8 }}>
            {veggie.tips[activeTab].title}
          </div>
          <p style={{ color:"#444",fontSize:14,lineHeight:1.65,margin:0 }}>
            {veggie.tips[activeTab].text}
          </p>
        </div>

        {/* Navigation arrows */}
        <div style={{ display:"flex",gap:10,marginTop:14 }}>
          <button onClick={() => setActiveTab(t => Math.max(0, t-1))} disabled={activeTab===0} style={{
            flex:1,padding:"11px",borderRadius:12,border:"1.5px solid #e5e7eb",
            background:"white",color:"#666",fontWeight:700,fontSize:14,
            cursor:activeTab===0?"not-allowed":"pointer",opacity:activeTab===0?0.4:1,
          }}>← Précédent</button>
          <button onClick={() => setActiveTab(t => Math.min(veggie.tips.length-1, t+1))} disabled={activeTab===veggie.tips.length-1} style={{
            flex:1,padding:"11px",borderRadius:12,border:"none",
            background:accentColor,color:"white",fontWeight:700,fontSize:14,
            cursor:activeTab===veggie.tips.length-1?"not-allowed":"pointer",
            opacity:activeTab===veggie.tips.length-1?0.5:1,
          }}>Suivant →</button>
        </div>
      </div>
    </div>
  );
}

function InfoBadge({ icon, label, color }) {
  return (
    <div style={{
      display:"flex",alignItems:"center",gap:4,
      background:color+"18",border:`1.5px solid ${color}44`,
      borderRadius:20,padding:"5px 10px",
    }}>
      <span style={{ fontSize:14 }}>{icon}</span>
      <span style={{ fontSize:12,color,fontWeight:700 }}>{label}</span>
    </div>
  );
}

// ─── MAIN ─────────────────────────────────────────────────────────────────
export default function SuperPousse() {
  const [showTutorial, setShowTutorial] = useState(true);
  const [tutorialStep, setTutorialStep] = useState(0);
  const [season, setSeason] = useState(0);
  const [day, setDay] = useState(1);
  const [coins, setCoins] = useState(30);
  const [plots, setPlots] = useState(() => Array(9).fill(null).map(emptyPlot));
  const [action, setAction] = useState("plant");
  const [chosenVeggie, setChosenVeggie] = useState(null);
  const [tipsVeggie, setTipsVeggie] = useState(null);
  const [notification, setNotification] = useState(null);
  const [totalHarvested, setTotalHarvested] = useState(0);
  const [confetti, setConfetti] = useState([]);

  const accentColor = SEASON_ACCENT[season];
  const currentSeason = SEASONS[season];
  const seasonalVeggies = VEGGIES.filter(v => currentSeason.veggies.includes(v.id));

  const burstConfetti = useCallback(() => {
    const items = Array(18).fill(0).map((_,i) => ({
      id:Date.now()+i, x:20+Math.random()*60,
      color:["#f59e0b","#10b981","#ef4444","#8b5cf6","#f472b6"][Math.floor(Math.random()*5)],
      delay:Math.random()*0.4,
    }));
    setConfetti(items);
    setTimeout(() => setConfetti([]), 2000);
  }, []);

  const notify = useCallback((msg, color) => {
    setNotification({ msg, color: color||accentColor });
    setTimeout(() => setNotification(null), 2200);
  }, [accentColor]);

  const nextDay = () => {
    const newDay = day + 1;
    setDay(newDay);
    setPlots(prev => prev.map(p => {
      if (p.state !== "growing") return p;
      const v = VEGGIES.find(v => v.id === p.veggieId);
      if (!v) return p;
      const watered = p.waterCount >= v.waterNeeded;
      const newProg = watered ? p.growProgress + 1 : p.growProgress;
      return { ...p, growProgress:newProg, waterCount:0, state: newProg >= v.growDays ? "ready" : "growing" };
    }));
    if (newDay % 10 === 0) setSeason(s => (s+1)%4);
    notify(`☀️ Jour ${newDay}`, accentColor);
  };

  const handlePlot = (index) => {
    const plot = plots[index];
    if (action === "plant") {
      if (plot.state !== "empty") { notify("❌ Déjà planté !", "#ef4444"); return; }
      if (!chosenVeggie) { notify("👆 Choisis un légume !", "#f59e0b"); return; }
      if (seasonalVeggies.length === 0) { notify("❄️ Rien ne pousse en hiver !", "#0284c7"); return; }
      const v = VEGGIES.find(v => v.id === chosenVeggie);
      setPlots(prev => prev.map((p,i) => i!==index ? p : { ...p, state:"growing", veggieId:v.id, growProgress:0, waterCount:0 }));
      notify(`${v.emoji} Planté !`, accentColor);
    } else if (action === "water") {
      if (plot.state !== "growing") { notify("❌ Rien à arroser !", "#ef4444"); return; }
      const v = VEGGIES.find(v => v.id === plot.veggieId);
      const newCount = Math.min(plot.waterCount+1, v.waterNeeded);
      setPlots(prev => prev.map((p,i) => i!==index ? p : { ...p, waterCount:newCount }));
      notify(newCount >= v.waterNeeded ? "✅ Bien arrosé !" : "💧 +1 arrosage", "#0284c7");
    } else if (action === "harvest") {
      if (plot.state !== "ready") { notify("⏳ Pas encore prêt !", "#f59e0b"); return; }
      const v = VEGGIES.find(v => v.id === plot.veggieId);
      setCoins(c => c+v.value);
      setTotalHarvested(t => t+1);
      setPlots(prev => prev.map((p,i) => i!==index ? p : emptyPlot()));
      burstConfetti();
      notify(`🎉 +${v.value} 🪙`, "#f59e0b");
    }
  };

  return (
    <div style={{ minHeight:"100vh", background:SEASON_BG[season], fontFamily:"'Segoe UI',system-ui,sans-serif", transition:"background 1s", userSelect:"none" }}>
      <style>{`
        @keyframes fall { 0%{transform:translateY(0) rotate(0deg);opacity:1} 100%{transform:translateY(220px) rotate(720deg);opacity:0} }
        @keyframes pulse { 0%,100%{box-shadow:0 0 0 0 rgba(22,163,74,0.4)} 50%{box-shadow:0 0 0 10px rgba(22,163,74,0)} }
        @keyframes bounce { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-6px)} }
      `}</style>

      {/* Confetti */}
      {confetti.map(c => (
        <div key={c.id} style={{ position:"fixed",top:"40%",left:`${c.x}%`,width:10,height:10,borderRadius:2,background:c.color,zIndex:998,animation:`fall 1.6s ${c.delay}s ease-out forwards`,pointerEvents:"none" }}/>
      ))}

      {/* Tutorial */}
      {showTutorial && <Tutorial step={tutorialStep} accentColor={accentColor} onNext={() => tutorialStep<4 ? setTutorialStep(t=>t+1) : setShowTutorial(false)} />}

      {/* Tips panel */}
      {tipsVeggie && <TipsPanel veggie={tipsVeggie} onClose={() => setTipsVeggie(null)} accentColor={accentColor} />}

      {/* Notification */}
      {notification && (
        <div style={{ position:"fixed",top:14,left:"50%",transform:"translateX(-50%)",background:"white",border:`2.5px solid ${notification.color}`,color:notification.color,borderRadius:14,padding:"9px 22px",fontWeight:800,fontSize:14,zIndex:997,boxShadow:"0 4px 20px rgba(0,0,0,0.12)",whiteSpace:"nowrap" }}>
          {notification.msg}
        </div>
      )}

      {/* Top bar */}
      <div style={{ display:"flex",alignItems:"center",justifyContent:"space-between",padding:"12px 14px",background:"rgba(255,255,255,0.7)",backdropFilter:"blur(8px)",borderBottom:"1px solid rgba(0,0,0,0.06)" }}>
        <div style={{ display:"flex",alignItems:"center",gap:8 }}>
          <span style={{ fontSize:26 }}>{currentSeason.emoji}</span>
          <div>
            <div style={{ fontWeight:800,fontSize:14,color:"#1a1a1a" }}>{currentSeason.label}</div>
            <div style={{ display:"flex",gap:2 }}>
              {Array(10).fill(0).map((_,i) => (
                <div key={i} style={{ width:5,height:5,borderRadius:99,background:(day%10)>i?accentColor:"#ddd" }}/>
              ))}
            </div>
          </div>
        </div>
        <div style={{ display:"flex",gap:8,alignItems:"center" }}>
          <div style={{ background:"#fef9c3",border:"1.5px solid #f59e0b",borderRadius:20,padding:"5px 12px",display:"flex",alignItems:"center",gap:5 }}>
            <span style={{ fontSize:18 }}>🪙</span>
            <span style={{ fontWeight:800,color:"#b45309",fontSize:16 }}>{coins}</span>
          </div>
          <button onClick={nextDay} style={{ width:44,height:44,borderRadius:12,border:"none",background:accentColor,color:"white",fontSize:20,cursor:"pointer",boxShadow:`0 4px 12px ${accentColor}66` }}>☀️</button>
        </div>
      </div>

      {/* Stats row */}
      <div style={{ display:"flex",justifyContent:"space-around",padding:"8px 16px",background:"rgba(255,255,255,0.5)" }}>
        <StatBadge icon="🧺" value={totalHarvested}/>
        <StatBadge icon="🌱" value={plots.filter(p=>p.state==="growing").length}/>
        <StatBadge icon="✅" value={plots.filter(p=>p.state==="ready").length}/>
        <button onClick={() => { setShowTutorial(true); setTutorialStep(0); }} style={{ background:"none",border:"1.5px solid #ddd",borderRadius:10,padding:"4px 10px",cursor:"pointer",fontSize:16 }}>❓</button>
      </div>

      {/* Action buttons */}
      <div style={{ display:"flex",gap:8,padding:"10px 12px 6px" }}>
        {[
          {a:"plant",icon:"🌱",color:"#16a34a",bg:"#dcfce7",label:"PLANTER"},
          {a:"water",icon:"🚿",color:"#0284c7",bg:"#dbeafe",label:"ARROSER"},
          {a:"harvest",icon:"🧺",color:"#ca8a04",bg:"#fef9c3",label:"RÉCOLTER"},
        ].map(({a,icon,color,bg,label}) => (
          <button key={a} onClick={() => setAction(a)} style={{
            flex:1,padding:"12px 4px",borderRadius:14,
            border:`2.5px solid ${action===a?color:"#e5e7eb"}`,
            background:action===a?bg:"white",
            fontSize:26,cursor:"pointer",
            transform:action===a?"scale(1.06)":"scale(1)",
            transition:"all 0.2s",
          }}>
            {icon}
            {action===a && <div style={{ fontSize:9,color,fontWeight:800,marginTop:2 }}>{label}</div>}
          </button>
        ))}
      </div>

      {/* Veggie picker with TIPS button */}
      {action === "plant" && (
        <div style={{ padding:"6px 12px 8px" }}>
          <div style={{ fontSize:10,color:"#999",fontWeight:600,letterSpacing:"0.06em",marginBottom:5 }}>
            LÉGUMES DE SAISON — Appuie longtemps pour les conseils 📖
          </div>
          <div style={{ display:"flex",gap:8,overflowX:"auto",paddingBottom:4 }}>
            {seasonalVeggies.length === 0 ? (
              <div style={{ flex:1,textAlign:"center",padding:"14px",background:"#e0f2fe",borderRadius:14,fontSize:28 }}>❄️</div>
            ) : seasonalVeggies.map(v => (
              <div key={v.id} style={{ display:"flex",flexDirection:"column",alignItems:"center",gap:4,flexShrink:0 }}>
                <button
                  onClick={() => setChosenVeggie(v.id)}
                  onContextMenu={(e) => { e.preventDefault(); setTipsVeggie(v); }}
                  style={{
                    width:62,height:62,borderRadius:16,border:"none",
                    background:chosenVeggie===v.id?`${accentColor}22`:"white",
                    outline:chosenVeggie===v.id?`3px solid ${accentColor}`:"2px solid #e5e7eb",
                    fontSize:30,cursor:"pointer",flexShrink:0,
                    transform:chosenVeggie===v.id?"scale(1.1)":"scale(1)",
                    transition:"all 0.2s",
                    animation:chosenVeggie===v.id?"bounce 0.8s infinite":"none",
                  }}>{v.emoji}</button>
                {/* Tips button — always visible */}
                <button
                  onClick={() => setTipsVeggie(v)}
                  style={{
                    background:accentColor+"22",border:`1.5px solid ${accentColor}55`,
                    borderRadius:8,padding:"2px 8px",
                    fontSize:11,color:accentColor,fontWeight:700,cursor:"pointer",
                    display:"flex",alignItems:"center",gap:3,
                  }}>
                  📖
                </button>
              </div>
            ))}
          </div>
        </div>
      )}

      {/* Garden grid */}
      <div style={{ display:"grid",gridTemplateColumns:"repeat(3,1fr)",gap:10,padding:"6px 12px 24px",maxWidth:440,margin:"0 auto" }}>
        {plots.map((plot,i) => {
          const veggie = VEGGIES.find(v => v.id === plot.veggieId);
          const isReady = plot.state === "ready";
          return (
            <div key={i} onClick={() => handlePlot(i)} style={{
              aspectRatio:"1",borderRadius:20,cursor:"pointer",
              background:isReady?"linear-gradient(145deg,#bbf7d0,#86efac)":plot.state==="growing"?"linear-gradient(145deg,#c8a45a,#a07040)":"linear-gradient(145deg,#d4a76a,#b8834a)",
              border:isReady?"3px solid #16a34a":plot.state==="growing"?"2px solid #92653a":"2px dashed #b8834a",
              display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",
              boxShadow:isReady?"0 0 0 4px #86efac66":"0 2px 8px rgba(0,0,0,0.1)",
              animation:isReady?"pulse 1.2s infinite":"none",
              transition:"all 0.3s",position:"relative",
            }}>
              {plot.state==="empty" && <span style={{ fontSize:30,opacity:0.35 }}>{action==="plant"&&chosenVeggie?"👆":"＋"}</span>}
              {plot.state==="growing" && veggie && (
                <>
                  <GrowIndicator progress={plot.growProgress} total={veggie.growDays} emoji={veggie.emoji}/>
                  <div style={{ position:"absolute",bottom:6,left:8,right:8 }}>
                    <WaterDrops count={plot.waterCount} needed={veggie.waterNeeded}/>
                  </div>
                  {action==="water" && <div style={{ position:"absolute",top:4,right:6 }}><HandHint action="water"/></div>}
                </>
              )}
              {isReady && veggie && (
                <>
                  <span style={{ fontSize:36,animation:"bounce 0.7s infinite" }}>{veggie.emoji}</span>
                  <span style={{ fontSize:10,color:"#14532d",fontWeight:900 }}>✅</span>
                  {action==="harvest" && <div style={{ position:"absolute",top:4,right:6 }}><HandHint action="harvest"/></div>}
                </>
              )}
            </div>
          );
        })}
      </div>

      {/* ── CONSEILS PANEL (bottom fixed) ── */}
      <div style={{
        position:"fixed",bottom:0,left:0,right:0,
        background:"rgba(255,255,255,0.95)",
        backdropFilter:"blur(10px)",
        borderTop:"1px solid #e5e7eb",
        padding:"10px 14px 16px",
        boxShadow:"0 -4px 20px rgba(0,0,0,0.08)",
      }}>
        <div style={{ fontSize:10,color:"#999",fontWeight:700,letterSpacing:"0.08em",marginBottom:6 }}>
          📖 ENVIE D'EN SAVOIR PLUS ?
        </div>
        <div style={{ display:"flex",gap:8,overflowX:"auto",paddingBottom:2 }}>
          {VEGGIES.map(v => (
            <button key={v.id} onClick={() => setTipsVeggie(v)} style={{
              display:"flex",alignItems:"center",gap:6,
              background:"white",border:"1.5px solid #e5e7eb",
              borderRadius:12,padding:"7px 12px",
              cursor:"pointer",flexShrink:0,
              fontSize:13,color:"#444",fontWeight:600,
              transition:"all 0.2s",
              boxShadow:"0 1px 4px rgba(0,0,0,0.06)",
            }}
              onMouseEnter={e => { e.currentTarget.style.borderColor=accentColor; e.currentTarget.style.color=accentColor; }}
              onMouseLeave={e => { e.currentTarget.style.borderColor="#e5e7eb"; e.currentTarget.style.color="#444"; }}
            >
              <span style={{ fontSize:20 }}>{v.emoji}</span>
              <span>{v.name}</span>
              <span style={{ fontSize:11,color:"#bbb" }}>→</span>
            </button>
          ))}
        </div>
      </div>
    </div>
  );
}

function StatBadge({ icon, value }) {
  return (
    <div style={{ textAlign:"center" }}>
      <div style={{ fontSize:20 }}>{icon}</div>
      <div style={{ fontWeight:800,fontSize:15,color:"#1a1a1a" }}>{value}</div>
    </div>
  );
}
