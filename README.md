import { useState, useEffect } from "react";

const TABS = ["اليوم", "السجل", "الأهداف"];

const CATEGORIES = [
  { id: "food", label: "أكل", emoji: "🍽️", type: "expense" },
  { id: "transport", label: "مواصلات", emoji: "🚗", type: "expense" },
  { id: "shopping", label: "تسوق", emoji: "🛍️", type: "expense" },
  { id: "bills", label: "فواتير", emoji: "💡", type: "expense" },
  { id: "other_exp", label: "غيره", emoji: "💸", type: "expense" },
  { id: "salary", label: "مرتب", emoji: "💰", type: "income" },
  { id: "freelance", label: "شغل حر", emoji: "💻", type: "income" },
  { id: "other_inc", label: "دخل تاني", emoji: "📥", type: "income" },
];

const todayKey = () => new Date().toISOString().split("T")[0];

const loadData = (key, fallback) => {
  try {
    const v = localStorage.getItem(key);
    return v ? JSON.parse(v) : fallback;
  } catch { return fallback; }
};

const saveData = (key, value) => {
  try { localStorage.setItem(key, JSON.stringify(value)); } catch {}
};

export default function App() {
  const [tab, setTab] = useState("اليوم");
  const [entries, setEntries] = useState(() => loadData("entries", {}));
  const [goals, setGoals] = useState(() => loadData("goals", { saving: "", sleep: "" }));
  const [form, setForm] = useState({ type: "expense", category: "food", amount: "", note: "", sleep: "" });
  const [msg, setMsg] = useState("");

  useEffect(() => { saveData("entries", entries); }, [entries]);
  useEffect(() => { saveData("goals", goals); }, [goals]);

  const today = todayKey();
  const todayData = entries[today] || { transactions: [], sleep: null };

  const flash = (text) => { setMsg(text); setTimeout(() => setMsg(""), 2000); };

  const addTransaction = () => {
    if (!form.amount || isNaN(form.amount) || Number(form.amount) <= 0) {
      flash("❌ اكتب مبلغ صح!"); return;
    }
    const tx = {
      id: Date.now(),
      type: form.type,
      category: form.category,
      amount: Number(form.amount),
      note: form.note,
      time: new Date().toLocaleTimeString("ar-EG", { hour: "2-digit", minute: "2-digit" }),
    };
    const updated = { ...entries, [today]: { ...todayData, transactions: [...(todayData.transactions || []), tx] } };
    setEntries(updated);
    setForm(f => ({ ...f, amount: "", note: "" }));
    flash("✅ تم التسجيل!");
  };

  const saveSleep = () => {
    if (!form.sleep) { flash("❌ اكتب ساعات النوم!"); return; }
    const updated = { ...entries, [today]: { ...todayData, sleep: Number(form.sleep) } };
    setEntries(updated);
    flash("✅ تم حفظ النوم!");
  };

  const deleteTransaction = (id) => {
    const txs = (todayData.transactions || []).filter(t => t.id !== id);
    setEntries({ ...entries, [today]: { ...todayData, transactions: txs } });
  };

  const totalIncome = (txs) => txs.filter(t => t.type === "income").reduce((s, t) => s + t.amount, 0);
  const totalExpense = (txs) => txs.filter(t => t.type === "expense").reduce((s, t) => s + t.amount, 0);

  // Last 7 days for history
  const last7 = Array.from({ length: 7 }, (_, i) => {
    const d = new Date(); d.setDate(d.getDate() - i);
    return d.toISOString().split("T")[0];
  }).reverse();

  const catInfo = (id) => CATEGORIES.find(c => c.id === id) || { label: id, emoji: "💳" };

  const sleepColor = (h) => {
    if (!h) return "#888";
    if (h >= 7 && h <= 9) return "#4ade80";
    if (h >= 5) return "#facc15";
    return "#f87171";
  };

  return (
    <div dir="rtl" style={{ fontFamily: "'Cairo', 'Segoe UI', sans-serif", background: "#0f172a", minHeight: "100vh", color: "#e2e8f0" }}>
      {/* Header */}
      <div style={{ background: "linear-gradient(135deg, #1e293b, #0f172a)", padding: "20px 24px 0", borderBottom: "1px solid #1e293b" }}>
        <div style={{ maxWidth: 480, margin: "0 auto" }}>
          <h1 style={{ margin: 0, fontSize: 22, fontWeight: 700, color: "#f8fafc" }}>📊 متابعتي اليومية</h1>
          <p style={{ margin: "4px 0 16px", color: "#64748b", fontSize: 13 }}>
            {new Date().toLocaleDateString("ar-EG", { weekday: "long", year: "numeric", month: "long", day: "numeric" })}
          </p>
          <div style={{ display: "flex", gap: 4 }}>
            {TABS.map(t => (
              <button key={t} onClick={() => setTab(t)} style={{
                flex: 1, padding: "10px 0", border: "none", borderRadius: "10px 10px 0 0", cursor: "pointer",
                fontFamily: "inherit", fontSize: 14, fontWeight: 600,
                background: tab === t ? "#6366f1" : "transparent",
                color: tab === t ? "#fff" : "#64748b",
                transition: "all 0.2s"
              }}>{t}</button>
            ))}
          </div>
        </div>
      </div>

      {msg && (
        <div style={{ position: "fixed", top: 16, left: "50%", transform: "translateX(-50%)", background: "#1e293b", border: "1px solid #334155", padding: "10px 20px", borderRadius: 12, fontSize: 14, zIndex: 999, boxShadow: "0 4px 20px rgba(0,0,0,0.4)" }}>
          {msg}
        </div>
      )}

      <div style={{ maxWidth: 480, margin: "0 auto", padding: "20px 16px" }}>

        {/* ───── TAB: اليوم ───── */}
        {tab === "اليوم" && (
          <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
            {/* Summary cards */}
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 10 }}>
              {[
                { label: "دخل", val: totalIncome(todayData.transactions || []), color: "#4ade80", icon: "📈" },
                { label: "مصاريف", val: totalExpense(todayData.transactions || []), color: "#f87171", icon: "📉" },
                { label: "صافي", val: totalIncome(todayData.transactions || []) - totalExpense(todayData.transactions || []), color: "#818cf8", icon: "💎" },
              ].map(c => (
                <div key={c.label} style={{ background: "#1e293b", borderRadius: 14, padding: "14px 10px", textAlign: "center", border: "1px solid #334155" }}>
                  <div style={{ fontSize: 20 }}>{c.icon}</div>
                  <div style={{ fontSize: 11, color: "#94a3b8", marginTop: 4 }}>{c.label}</div>
                  <div style={{ fontSize: 15, fontWeight: 700, color: c.color, marginTop: 2 }}>{c.val.toLocaleString("ar-EG")} ج</div>
                </div>
              ))}
            </div>

            {/* Sleep card */}
            <div style={{ background: "#1e293b", borderRadius: 16, padding: 16, border: "1px solid #334155" }}>
              <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 12 }}>
                <span style={{ fontSize: 20 }}>😴</span>
                <span style={{ fontWeight: 600, fontSize: 15 }}>النوم النهارده</span>
                {todayData.sleep && (
                  <span style={{ marginRight: "auto", background: sleepColor(todayData.sleep) + "22", color: sleepColor(todayData.sleep), padding: "2px 10px", borderRadius: 20, fontSize: 13, fontWeight: 700 }}>
                    {todayData.sleep} ساعة
                  </span>
                )}
              </div>
              <div style={{ display: "flex", gap: 8 }}>
                <input type="number" min="0" max="24" placeholder="عدد ساعات النوم" value={form.sleep}
                  onChange={e => setForm(f => ({ ...f, sleep: e.target.value }))}
                  style={{ flex: 1, background: "#0f172a", border: "1px solid #334155", borderRadius: 10, padding: "10px 12px", color: "#e2e8f0", fontSize: 14, fontFamily: "inherit" }} />
                <button onClick={saveSleep} style={{ background: "#6366f1", border: "none", borderRadius: 10, padding: "10px 16px", color: "#fff", fontWeight: 600, cursor: "pointer", fontFamily: "inherit" }}>حفظ</button>
              </div>
            </div>

            {/* Add transaction */}
            <div style={{ background: "#1e293b", borderRadius: 16, padding: 16, border: "1px solid #334155" }}>
              <div style={{ fontWeight: 600, marginBottom: 12, fontSize: 15 }}>➕ إضافة معاملة</div>

              {/* Type toggle */}
              <div style={{ display: "flex", gap: 6, marginBottom: 12, background: "#0f172a", borderRadius: 10, padding: 4 }}>
                {[{ v: "expense", l: "مصروف 💸" }, { v: "income", l: "دخل 💰" }].map(opt => (
                  <button key={opt.v} onClick={() => setForm(f => ({ ...f, type: opt.v, category: opt.v === "expense" ? "food" : "salary" }))}
                    style={{ flex: 1, padding: "8px 0", border: "none", borderRadius: 8, cursor: "pointer", fontFamily: "inherit", fontSize: 13, fontWeight: 600,
                      background: form.type === opt.v ? (opt.v === "expense" ? "#dc2626" : "#16a34a") : "transparent",
                      color: form.type === opt.v ? "#fff" : "#64748b" }}>
                    {opt.l}
                  </button>
                ))}
              </div>

              {/* Category */}
              <div style={{ display: "flex", flexWrap: "wrap", gap: 6, marginBottom: 12 }}>
                {CATEGORIES.filter(c => c.type === form.type).map(c => (
                  <button key={c.id} onClick={() => setForm(f => ({ ...f, category: c.id }))}
                    style={{ padding: "6px 12px", border: `1.5px solid ${form.category === c.id ? "#6366f1" : "#334155"}`,
                      borderRadius: 20, cursor: "pointer", fontFamily: "inherit", fontSize: 13,
                      background: form.category === c.id ? "#6366f122" : "transparent",
                      color: form.category === c.id ? "#818cf8" : "#94a3b8" }}>
                    {c.emoji} {c.label}
                  </button>
                ))}
              </div>

              <input type="number" placeholder="المبلغ (جنيه)" value={form.amount}
                onChange={e => setForm(f => ({ ...f, amount: e.target.value }))}
                style={{ width: "100%", background: "#0f172a", border: "1px solid #334155", borderRadius: 10, padding: "10px 12px", color: "#e2e8f0", fontSize: 14, fontFamily: "inherit", boxSizing: "border-box", marginBottom: 8 }} />
              <input type="text" placeholder="ملاحظة (اختياري)" value={form.note}
                onChange={e => setForm(f => ({ ...f, note: e.target.value }))}
                style={{ width: "100%", background: "#0f172a", border: "1px solid #334155", borderRadius: 10, padding: "10px 12px", color: "#e2e8f0", fontSize: 14, fontFamily: "inherit", boxSizing: "border-box", marginBottom: 12 }} />
              <button onClick={addTransaction} style={{ width: "100%", background: "linear-gradient(135deg, #6366f1, #4f46e5)", border: "none", borderRadius: 12, padding: "12px 0", color: "#fff", fontWeight: 700, fontSize: 15, cursor: "pointer", fontFamily: "inherit" }}>
                تسجيل ✓
              </button>
            </div>

            {/* Today transactions */}
            {(todayData.transactions || []).length > 0 && (
              <div style={{ background: "#1e293b", borderRadius: 16, padding: 16, border: "1px solid #334155" }}>
                <div style={{ fontWeight: 600, marginBottom: 12, fontSize: 15 }}>📋 معاملات النهارده</div>
                {[...(todayData.transactions || [])].reverse().map(tx => {
                  const cat = catInfo(tx.category);
                  return (
                    <div key={tx.id} style={{ display: "flex", alignItems: "center", gap: 10, padding: "10px 0", borderBottom: "1px solid #0f172a" }}>
                      <span style={{ fontSize: 22 }}>{cat.emoji}</span>
                      <div style={{ flex: 1 }}>
                        <div style={{ fontSize: 14, fontWeight: 600 }}>{cat.label} {tx.note ? `· ${tx.note}` : ""}</div>
                        <div style={{ fontSize: 12, color: "#64748b" }}>{tx.time}</div>
                      </div>
                      <div style={{ fontWeight: 700, color: tx.type === "income" ? "#4ade80" : "#f87171", fontSize: 15 }}>
                        {tx.type === "income" ? "+" : "-"}{tx.amount.toLocaleString("ar-EG")} ج
                      </div>
                      <button onClick={() => deleteTransaction(tx.id)} style={{ background: "none", border: "none", color: "#475569", cursor: "pointer", fontSize: 16, padding: "0 4px" }}>🗑️</button>
                    </div>
                  );
                })}
              </div>
            )}
          </div>
        )}

        {/* ───── TAB: السجل ───── */}
        {tab === "السجل" && (
          <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
            <div style={{ color: "#64748b", fontSize: 13, textAlign: "center" }}>آخر 7 أيام</div>
            {last7.map(d => {
              const data = entries[d] || { transactions: [], sleep: null };
              const inc = totalIncome(data.transactions || []);
              const exp = totalExpense(data.transactions || []);
              const net = inc - exp;
              const label = d === today ? "النهارده" : new Date(d).toLocaleDateString("ar-EG", { weekday: "short", month: "short", day: "numeric" });
              return (
                <div key={d} style={{ background: "#1e293b", borderRadius: 14, padding: 14, border: "1px solid #334155" }}>
                  <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 8 }}>
                    <span style={{ fontWeight: 600, fontSize: 14 }}>{label}</span>
                    <span style={{ fontSize: 12, color: sleepColor(data.sleep), fontWeight: 600 }}>
                      {data.sleep ? `😴 ${data.sleep}س` : "😴 —"}
                    </span>
                  </div>
                  <div style={{ display: "flex", gap: 8 }}>
                    <div style={{ flex: 1, textAlign: "center", background: "#16a34a11", borderRadius: 8, padding: "6px 0" }}>
                      <div style={{ fontSize: 11, color: "#94a3b8" }}>دخل</div>
                      <div style={{ fontSize: 13, fontWeight: 700, color: "#4ade80" }}>{inc.toLocaleString("ar-EG")} ج</div>
                    </div>
                    <div style={{ flex: 1, textAlign: "center", background: "#dc262611", borderRadius: 8, padding: "6px 0" }}>
                      <div style={{ fontSize: 11, color: "#94a3b8" }}>مصاريف</div>
                      <div style={{ fontSize: 13, fontWeight: 700, color: "#f87171" }}>{exp.toLocaleString("ar-EG")} ج</div>
                    </div>
                    <div style={{ flex: 1, textAlign: "center", background: "#6366f111", borderRadius: 8, padding: "6px 0" }}>
                      <div style={{ fontSize: 11, color: "#94a3b8" }}>صافي</div>
                      <div style={{ fontSize: 13, fontWeight: 700, color: net >= 0 ? "#818cf8" : "#f87171" }}>{net.toLocaleString("ar-EG")} ج</div>
                    </div>
                  </div>
                </div>
              );
            })}
          </div>
        )}

        {/* ───── TAB: الأهداف ───── */}
        {tab === "الأهداف" && (
          <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
            {/* Saving goal */}
            <div style={{ background: "#1e293b", borderRadius: 16, padding: 16, border: "1px solid #334155" }}>
              <div style={{ fontWeight: 600, marginBottom: 12, fontSize: 15 }}>🎯 هدف الادخار الشهري</div>
              <div style={{ display: "flex", gap: 8, marginBottom: 12 }}>
                <input type="number" placeholder="المبلغ المستهدف" value={goals.saving}
                  onChange={e => setGoals(g => ({ ...g, saving: e.target.value }))}
                  style={{ flex: 1, background: "#0f172a", border: "1px solid #334155", borderRadius: 10, padding: "10px 12px", color: "#e2e8f0", fontSize: 14, fontFamily: "inherit" }} />
                <span style={{ alignSelf: "center", color: "#64748b" }}>ج</span>
              </div>
              {(() => {
                const thisMonth = new Date().toISOString().slice(0, 7);
                const monthEntries = Object.entries(entries).filter(([d]) => d.startsWith(thisMonth));
                const totalNet = monthEntries.reduce((s, [, data]) => {
                  return s + totalIncome(data.transactions || []) - totalExpense(data.transactions || []);
                }, 0);
                const goal = Number(goals.saving) || 0;
                const pct = goal > 0 ? Math.min(100, Math.round((totalNet / goal) * 100)) : 0;
                return (
                  <div>
                    <div style={{ display: "flex", justifyContent: "space-between", fontSize: 13, color: "#94a3b8", marginBottom: 6 }}>
                      <span>تم ادخار: {totalNet.toLocaleString("ar-EG")} ج</span>
                      <span>{pct}%</span>
                    </div>
                    <div style={{ background: "#0f172a", borderRadius: 20, height: 12, overflow: "hidden" }}>
                      <div style={{ width: `${pct}%`, height: "100%", background: pct >= 100 ? "#4ade80" : "linear-gradient(90deg, #6366f1, #818cf8)", borderRadius: 20, transition: "width 0.5s" }} />
                    </div>
                    {goal > 0 && totalNet >= goal && <div style={{ color: "#4ade80", fontSize: 13, marginTop: 8, textAlign: "center" }}>🎉 وصلت هدفك!</div>}
                  </div>
                );
              })()}
            </div>

            {/* Sleep goal */}
            <div style={{ background: "#1e293b", borderRadius: 16, padding: 16, border: "1px solid #334155" }}>
              <div style={{ fontWeight: 600, marginBottom: 12, fontSize: 15 }}>😴 هدف النوم اليومي (ساعات)</div>
              <div style={{ display: "flex", gap: 8, marginBottom: 12 }}>
                <input type="number" min="1" max="12" placeholder="الهدف (مثلاً 8)" value={goals.sleep}
                  onChange={e => setGoals(g => ({ ...g, sleep: e.target.value }))}
                  style={{ flex: 1, background: "#0f172a", border: "1px solid #334155", borderRadius: 10, padding: "10px 12px", color: "#e2e8f0", fontSize: 14, fontFamily: "inherit" }} />
                <span style={{ alignSelf: "center", color: "#64748b" }}>ساعة</span>
              </div>
              {(() => {
                const goal = Number(goals.sleep) || 0;
                const last7sleep = last7.map(d => (entries[d] || {}).sleep).filter(Boolean);
                const avg = last7sleep.length ? (last7sleep.reduce((s, v) => s + v, 0) / last7sleep.length).toFixed(1) : null;
                return avg && goal > 0 ? (
                  <div style={{ background: "#0f172a", borderRadius: 10, padding: 12 }}>
                    <div style={{ fontSize: 13, color: "#94a3b8" }}>متوسط آخر 7 أيام:</div>
                    <div style={{ fontSize: 22, fontWeight: 700, color: sleepColor(Number(avg)), marginTop: 4 }}>{avg} ساعة</div>
                    <div style={{ fontSize: 12, color: "#64748b", marginTop: 2 }}>
                      {Number(avg) >= goal ? "✅ بتحقق هدفك!" : `⚠️ محتاج ${(goal - Number(avg)).toFixed(1)} ساعة أكتر`}
                    </div>
                  </div>
                ) : <div style={{ color: "#475569", fontSize: 13 }}>سجّل نومك الأول عشان تشوف الإحصائيات</div>;
              })()}
            </div>

            {/* Monthly overview */}
            <div style={{ background: "#1e293b", borderRadius: 16, padding: 16, border: "1px solid #334155" }}>
              <div style={{ fontWeight: 600, marginBottom: 12, fontSize: 15 }}>📅 ملخص الشهر ده</div>
              {(() => {
                const thisMonth = new Date().toISOString().slice(0, 7);
                const monthEntries = Object.entries(entries).filter(([d]) => d.startsWith(thisMonth));
                const inc = monthEntries.reduce((s, [, d]) => s + totalIncome(d.transactions || []), 0);
                const exp = monthEntries.reduce((s, [, d]) => s + totalExpense(d.transactions || []), 0);
                return (
                  <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                    {[
                      { label: "إجمالي الدخل", val: inc, color: "#4ade80" },
                      { label: "إجمالي المصاريف", val: exp, color: "#f87171" },
                      { label: "الصافي", val: inc - exp, color: "#818cf8" },
                    ].map(r => (
                      <div key={r.label} style={{ display: "flex", justifyContent: "space-between", padding: "8px 0", borderBottom: "1px solid #0f172a" }}>
                        <span style={{ color: "#94a3b8", fontSize: 14 }}>{r.label}</span>
                        <span style={{ fontWeight: 700, color: r.color, fontSize: 14 }}>{r.val.toLocaleString("ar-EG")} ج</span>
                      </div>
                    ))}
                  </div>
                );
              })()}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
