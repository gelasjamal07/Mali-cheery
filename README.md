<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مالی جیری — ماڵی داهێنان و بەهرە</title>
<style>
/* ===== FONTS ===== */
@font-face{font-family:'KurdSans';src:local('Tahoma'),local('Arial Unicode MS'),local('Noto Sans Arabic');}

:root{
  --teal:#0A5C5C;
  --teal2:#0E7A7A;
  --teal3:#14A89A;
  --gold:#F5A623;
  --gold2:#FFD166;
  --gold3:#FFF0BC;
  --rose:#F45B69;
  --mint:#06D6A0;
  --cream:#FFFDF5;
  --warm:#FFF8E7;
  --dark:#0A1628;
  --text:#1A2E2E;
  --gray:#6B8080;
  --light:#F0F9F8;
  --border:rgba(10,92,92,0.12);
  --ff:"Tahoma","Arial Unicode MS","Segoe UI",Arial,sans-serif;
}

*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:var(--ff);background:var(--cream);color:var(--text);direction:rtl;overflow-x:hidden}
::-webkit-scrollbar{width:5px}
::-webkit-scrollbar-thumb{background:var(--teal3);border-radius:10px}
img{max-width:100%}

/* ===== LOCK ===== */
#lockScreen{
  position:fixed;inset:0;z-index:9999;
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:1.8rem;
  background:radial-gradient(ellipse at 20% 50%,#0A3D3D 0%,#061818 60%,#020C0C 100%);
  overflow:hidden;
}
.lock-particles{position:absolute;inset:0;pointer-events:none}
.lp{position:absolute;border-radius:50%;animation:lpFloat linear infinite;opacity:0}
@keyframes lpFloat{
  0%{transform:translateY(100vh) scale(0);opacity:0}
  10%{opacity:0.6}
  90%{opacity:0.3}
  100%{transform:translateY(-20vh) scale(1.5);opacity:0}
}
.lock-logo-wrap{
  display:flex;flex-direction:column;align-items:center;gap:0.5rem;
  animation:lockFadeIn 1s ease;
}
@keyframes lockFadeIn{from{opacity:0;transform:translateY(-20px)}to{opacity:1;transform:translateY(0)}}
.lock-logo-svg{
  filter:drop-shadow(0 0 30px rgba(245,166,35,0.5));
  animation:lockGlow 3s ease-in-out infinite;
}
@keyframes lockGlow{
  0%,100%{filter:drop-shadow(0 0 20px rgba(245,166,35,0.4))}
  50%{filter:drop-shadow(0 0 50px rgba(245,166,35,0.8))}
}
.lock-brand{
  color:var(--gold2);font-size:2rem;font-weight:900;
  letter-spacing:2px;text-align:center;
}
.lock-tagline{color:rgba(255,255,255,0.45);font-size:0.82rem;text-align:center}

.lock-pin-wrap{
  background:rgba(255,255,255,0.04);
  border:1px solid rgba(245,166,35,0.2);
  border-radius:24px;padding:2rem 2.5rem;
  backdrop-filter:blur(20px);
  display:flex;flex-direction:column;align-items:center;gap:1.2rem;
  min-width:300px;
}
.lock-pin-label{color:rgba(255,255,255,0.6);font-size:0.85rem;font-weight:600}
.lock-dots{display:flex;gap:14px}
.ld{
  width:16px;height:16px;border-radius:50%;
  border:2px solid rgba(245,166,35,0.3);
  background:transparent;transition:all 0.3s;
}
.ld.on{background:var(--gold);border-color:var(--gold);box-shadow:0 0 12px var(--gold)}
.lock-input-row{
  display:flex;align-items:center;gap:10px;
  background:rgba(255,255,255,0.06);
  border:1.5px solid rgba(245,166,35,0.2);
  border-radius:16px;padding:0.75rem 1.2rem;width:100%;
  transition:border-color 0.3s;
}
.lock-input-row:focus-within{border-color:var(--gold)}
.lock-input-row span{font-size:1.1rem;opacity:0.7}
#lockInput{
  background:transparent;border:none;outline:none;
  color:white;font-family:var(--ff);font-size:1.4rem;
  letter-spacing:8px;text-align:center;flex:1;direction:ltr;
  min-width:0;
}
#lockInput::placeholder{color:rgba(255,255,255,0.2);letter-spacing:0;font-size:0.85rem;direction:rtl}
#lockBtn{
  width:100%;
  background:linear-gradient(135deg,var(--gold),#F07820);
  color:white;border:none;border-radius:14px;
  padding:0.9rem;font-family:var(--ff);
  font-size:1rem;font-weight:800;cursor:pointer;
  box-shadow:0 6px 25px rgba(245,166,35,0.4);
  transition:all 0.3s;
}
#lockBtn:hover{transform:translateY(-2px);box-shadow:0 10px 35px rgba(245,166,35,0.55)}
#lockErr{color:#F45B69;font-size:0.85rem;display:none;text-align:center}
.lock-hint{color:rgba(255,255,255,0.18);font-size:0.72rem;text-align:center}

/* ===== NAVBAR ===== */
nav{
  position:fixed;top:0;right:0;left:0;z-index:500;
  padding:0.8rem 4%;
  display:flex;align-items:center;justify-content:space-between;
  background:rgba(255,253,245,0.95);
  backdrop-filter:blur(20px);
  border-bottom:1px solid var(--border);
  transition:all 0.3s;
}
.logo-link{display:flex;align-items:center;gap:10px;text-decoration:none}
.logo-svg{transition:transform 0.3s;filter:drop-shadow(0 2px 8px rgba(10,92,92,0.25))}
.logo-link:hover .logo-svg{transform:scale(1.05) rotate(-3deg)}
.logo-txt .ln{font-size:1.15rem;font-weight:900;color:var(--teal)}
.logo-txt .ls{font-size:0.67rem;color:var(--gold);font-weight:700}
.nav-ul{display:flex;list-style:none;gap:1.2rem;align-items:center}
.nav-ul a{
  text-decoration:none;color:var(--gray);
  font-weight:700;font-size:0.85rem;
  padding:0.4rem 0.7rem;border-radius:8px;transition:all 0.2s;
}
.nav-ul a:hover{color:var(--teal);background:var(--light)}
.nav-cta{
  background:linear-gradient(135deg,var(--teal),var(--teal3))!important;
  color:white!important;padding:0.55rem 1.3rem!important;
  border-radius:50px!important;
  box-shadow:0 4px 15px rgba(10,92,92,0.3);
}
.nav-cta:hover{box-shadow:0 6px 22px rgba(10,92,92,0.45)!important;transform:translateY(-1px)}
.hbg{display:none;flex-direction:column;gap:5px;cursor:pointer;padding:4px;border:none;background:none}
.hbg span{display:block;width:22px;height:2px;background:var(--teal);border-radius:2px;transition:all 0.3s}

/* ===== HERO ===== */
.hero{
  min-height:100vh;display:flex;align-items:center;
  padding:110px 4% 70px;
  position:relative;overflow:hidden;
}
.hero-bg{
  position:absolute;inset:0;
  background:linear-gradient(135deg,#FFFDF5 0%,#E8F5F5 35%,#FFF8E7 65%,#FFFDF5 100%);
}
.hero-pattern{
  position:absolute;inset:0;
  background-image:radial-gradient(circle,rgba(10,92,92,0.05) 1px,transparent 1px);
  background-size:30px 30px;
}
.hero-blob1{
  position:absolute;top:-100px;left:-150px;
  width:500px;height:500px;border-radius:50%;
  background:radial-gradient(circle,rgba(20,168,154,0.12),transparent 70%);
  animation:blobDrift 8s ease-in-out infinite;
}
.hero-blob2{
  position:absolute;bottom:-50px;right:5%;
  width:400px;height:400px;border-radius:50%;
  background:radial-gradient(circle,rgba(245,166,35,0.1),transparent 70%);
  animation:blobDrift 11s ease-in-out infinite reverse;
}
@keyframes blobDrift{0%,100%{transform:scale(1) translate(0,0)}50%{transform:scale(1.1) translate(20px,-20px)}}

.hero-content{max-width:560px;position:relative;z-index:1}
.hero-badge{
  display:inline-flex;align-items:center;gap:8px;
  background:white;border:1.5px solid rgba(20,168,154,0.25);
  padding:0.4rem 1rem;border-radius:50px;
  font-size:0.8rem;font-weight:700;color:var(--teal3);
  margin-bottom:1.5rem;box-shadow:0 2px 15px rgba(10,92,92,0.1);
  animation:slideUp 0.8s ease both;
}
.hero h1{
  font-size:clamp(2rem,5vw,3.4rem);font-weight:900;
  line-height:1.2;color:var(--text);margin-bottom:1.2rem;
  animation:slideUp 0.8s ease 0.1s both;
}
.hero h1 .hl{
  background:linear-gradient(135deg,var(--teal),var(--teal3),var(--mint));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
}
.hero p{
  color:var(--gray);line-height:2;font-size:1rem;
  margin-bottom:2.2rem;animation:slideUp 0.8s ease 0.2s both;
}
.hero-btns{display:flex;gap:1rem;flex-wrap:wrap;animation:slideUp 0.8s ease 0.3s both}
.btn-teal{
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  color:white;text-decoration:none;
  padding:0.85rem 1.8rem;border-radius:50px;
  font-weight:800;font-size:0.9rem;
  box-shadow:0 6px 22px rgba(10,92,92,0.35);
  transition:all 0.3s;display:inline-flex;align-items:center;gap:8px;border:none;cursor:pointer;font-family:var(--ff);
}
.btn-teal:hover{transform:translateY(-3px);box-shadow:0 10px 30px rgba(10,92,92,0.45)}
.btn-gold{
  background:linear-gradient(135deg,var(--gold),#F07820);
  color:white;text-decoration:none;
  padding:0.85rem 1.8rem;border-radius:50px;
  font-weight:800;font-size:0.9rem;
  box-shadow:0 6px 22px rgba(245,166,35,0.4);
  transition:all 0.3s;display:inline-flex;align-items:center;gap:8px;border:none;cursor:pointer;font-family:var(--ff);
}
.btn-gold:hover{transform:translateY(-3px);box-shadow:0 10px 30px rgba(245,166,35,0.5)}
.btn-ghost{
  background:transparent;color:var(--teal);text-decoration:none;
  padding:0.85rem 1.8rem;border-radius:50px;
  font-weight:800;font-size:0.9rem;
  border:2px solid rgba(10,92,92,0.2);
  transition:all 0.3s;display:inline-flex;align-items:center;gap:8px;
}
.btn-ghost:hover{border-color:var(--teal);background:var(--light)}

.hero-stats{
  display:flex;gap:2rem;margin-top:2.5rem;
  padding-top:2rem;border-top:1px solid var(--border);
  animation:slideUp 0.8s ease 0.4s both;flex-wrap:wrap;
}
.st-n{font-size:1.8rem;font-weight:900;color:var(--teal)}
.st-l{font-size:0.75rem;color:var(--gray);font-weight:600;margin-top:2px}

.hero-visual{
  position:absolute;left:4%;top:50%;transform:translateY(-50%);
  width:360px;z-index:1;
}
.hv-main{
  width:100%;aspect-ratio:1;
  background:linear-gradient(135deg,var(--teal),var(--teal3),var(--mint));
  border-radius:38% 62% 63% 37%/41% 44% 56% 59%;
  animation:morphBlob 9s ease-in-out infinite;
  display:flex;align-items:center;justify-content:center;
  font-size:6.5rem;
  box-shadow:0 30px 80px rgba(10,92,92,0.3);
}
@keyframes morphBlob{
  0%,100%{border-radius:38% 62% 63% 37%/41% 44% 56% 59%}
  33%{border-radius:62% 38% 41% 59%/56% 57% 43% 44%}
  66%{border-radius:45% 55% 57% 43%/60% 40% 60% 40%}
}
.hv-float{
  position:absolute;background:white;border-radius:16px;
  padding:0.65rem 1rem;
  box-shadow:0 8px 25px rgba(0,0,0,0.1);
  display:flex;align-items:center;gap:8px;
  font-size:0.78rem;font-weight:700;color:var(--text);white-space:nowrap;
  animation:floatCard 3s ease-in-out infinite;
}
.hv-float:nth-child(2){top:10%;right:-20px;animation-delay:0s}
.hv-float:nth-child(3){bottom:15%;right:-10px;animation-delay:1s}
.hv-float:nth-child(4){top:35%;left:-20px;animation-delay:2s}
@keyframes floatCard{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}}
.hv-dot{width:8px;height:8px;border-radius:50%}
.dc-teal{background:var(--teal3)}
.dc-gold{background:var(--gold)}
.dc-mint{background:var(--mint)}

@keyframes slideUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:translateY(0)}}

/* ===== SUPERVISOR STRIP ===== */
.sup-strip{
  background:linear-gradient(135deg,var(--teal),var(--teal2));
  padding:1.5rem 4%;display:flex;align-items:center;
  justify-content:center;gap:2rem;flex-wrap:wrap;
}
.sup-card{
  display:flex;align-items:center;gap:12px;
  background:rgba(255,255,255,0.12);
  border:1px solid rgba(255,255,255,0.2);
  border-radius:16px;padding:0.8rem 1.5rem;
}
.sup-avatar{
  width:48px;height:48px;border-radius:50%;
  background:linear-gradient(135deg,var(--gold),#F07820);
  display:flex;align-items:center;justify-content:center;
  font-size:1.4rem;flex-shrink:0;
  box-shadow:0 3px 12px rgba(245,166,35,0.5);
}
.sup-info h4{color:white;font-size:0.95rem;font-weight:900}
.sup-info p{color:rgba(255,255,255,0.7);font-size:0.75rem}
.sup-phones{display:flex;gap:1rem;flex-wrap:wrap;align-items:center}
.sup-phone{
  display:flex;align-items:center;gap:8px;
  background:rgba(255,255,255,0.1);
  border:1px solid rgba(255,255,255,0.2);
  border-radius:12px;padding:0.6rem 1rem;
  color:white;text-decoration:none;transition:all 0.2s;
}
.sup-phone:hover{background:rgba(255,255,255,0.2)}
.sup-phone span{font-size:0.85rem;font-weight:700}

/* ===== SECTIONS ===== */
section{padding:85px 4%}
.s-hd{text-align:center;margin-bottom:3.5rem}
.s-badge{
  display:inline-block;
  background:linear-gradient(135deg,rgba(10,92,92,0.1),rgba(20,168,154,0.1));
  color:var(--teal);padding:0.38rem 1.1rem;
  border-radius:50px;font-size:0.8rem;font-weight:800;
  margin-bottom:0.8rem;border:1px solid rgba(10,92,92,0.15);
}
.s-hd h2{font-size:clamp(1.7rem,3vw,2.5rem);font-weight:900;color:var(--text);margin-bottom:0.8rem;line-height:1.25}
.s-hd h2 .hl{background:linear-gradient(135deg,var(--teal),var(--teal3));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.s-hd p{color:var(--gray);font-size:0.95rem;line-height:1.9;max-width:560px;margin:0 auto}

/* ===== PROGRAMS ===== */
#programs{background:white}
.prog-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.6rem;max-width:1200px;margin:0 auto}
.pc{
  background:var(--cream);border-radius:22px;padding:2rem;
  border:1px solid var(--border);transition:all 0.35s;
  position:relative;overflow:hidden;
}
.pc::before{
  content:'';position:absolute;
  top:0;right:0;left:0;height:3px;
  background:linear-gradient(135deg,var(--teal),var(--teal3),var(--mint));
  transform:scaleX(0);transform-origin:right;transition:transform 0.35s;
}
.pc:hover{transform:translateY(-7px);box-shadow:0 18px 45px rgba(10,92,92,0.12);border-color:rgba(10,92,92,0.2)}
.pc:hover::before{transform:scaleX(1)}
.pc-icon{
  width:60px;height:60px;border-radius:18px;
  display:flex;align-items:center;justify-content:center;
  font-size:1.7rem;margin-bottom:1.2rem;
}
.pci1{background:linear-gradient(135deg,#E8F5F5,#B2E5E5)}
.pci2{background:linear-gradient(135deg,#FFF5E0,#FFE5A0)}
.pci3{background:linear-gradient(135deg,#E0FFF5,#A0F0D5)}
.pci4{background:linear-gradient(135deg,#E8F0FF,#C0D0FF)}
.pci5{background:linear-gradient(135deg,#FFE8F0,#FFB8D0)}
.pci6{background:linear-gradient(135deg,#F0F0E8,#D8D8A0)}
.pc h3{font-size:1.1rem;font-weight:900;color:var(--text);margin-bottom:0.7rem}
.pc p{color:var(--gray);font-size:0.86rem;line-height:1.9;margin-bottom:1.2rem}
.ptags{display:flex;flex-wrap:wrap;gap:5px}
.ptag{background:var(--light);color:var(--teal);padding:0.22rem 0.65rem;border-radius:50px;font-size:0.7rem;font-weight:700;border:1px solid var(--border)}

/* ===== TALENT DISCOVERY ===== */
#talent{background:linear-gradient(135deg,#0A1628 0%,#0A3D3D 50%,#0A1628 100%);position:relative;overflow:hidden}
#talent::before{
  content:'';position:absolute;inset:0;
  background-image:radial-gradient(circle,rgba(20,168,154,0.08) 1px,transparent 1px);
  background-size:25px 25px;
}
.talent-intro{
  text-align:center;margin-bottom:3.5rem;position:relative;z-index:1;
}
.talent-intro .s-badge{background:rgba(245,166,35,0.15);color:var(--gold2);border-color:rgba(245,166,35,0.2)}
.talent-intro h2{color:white;font-size:clamp(1.7rem,3vw,2.5rem);font-weight:900;margin-bottom:0.8rem}
.talent-intro h2 .hl{background:linear-gradient(135deg,var(--gold),var(--gold2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.talent-intro p{color:rgba(255,255,255,0.6);font-size:0.95rem;line-height:1.9;max-width:560px;margin:0 auto}

.talent-areas{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:1.5rem;max-width:1100px;margin:0 auto 3rem;position:relative;z-index:1;
}
.ta{
  background:rgba(255,255,255,0.05);
  border:1px solid rgba(255,255,255,0.08);
  border-radius:20px;padding:1.8rem 1.4rem;text-align:center;
  transition:all 0.35s;cursor:pointer;
}
.ta:hover{
  background:rgba(255,255,255,0.1);
  border-color:var(--gold);
  transform:translateY(-6px);
  box-shadow:0 15px 40px rgba(245,166,35,0.15);
}
.ta-icon{font-size:2.8rem;margin-bottom:0.8rem;display:block}
.ta h4{color:white;font-size:0.95rem;font-weight:800;margin-bottom:0.5rem}
.ta p{color:rgba(255,255,255,0.5);font-size:0.78rem;line-height:1.7}
.ta-badge{
  display:inline-block;margin-top:0.7rem;
  padding:0.2rem 0.6rem;border-radius:50px;
  font-size:0.68rem;font-weight:800;
}
.tb-new{background:rgba(245,166,35,0.2);color:var(--gold2)}
.tb-pop{background:rgba(6,214,160,0.2);color:#7EFFD9}

/* Puzzle activity */
.puzzle-wrap{
  max-width:800px;margin:0 auto;position:relative;z-index:1;
  background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);
  border-radius:28px;padding:2.5rem;
}
.puzzle-title{
  display:flex;align-items:center;gap:12px;
  color:white;font-size:1.1rem;font-weight:900;margin-bottom:0.5rem;
}
.puzzle-sub{color:rgba(255,255,255,0.5);font-size:0.85rem;margin-bottom:1.8rem}
.puzzle-tabs{display:flex;gap:0.7rem;margin-bottom:1.8rem;flex-wrap:wrap}
.pt{
  background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);
  border-radius:50px;padding:0.4rem 1rem;
  color:rgba(255,255,255,0.5);font-family:var(--ff);
  font-size:0.8rem;font-weight:700;cursor:pointer;transition:all 0.25s;
}
.pt.on{background:linear-gradient(135deg,var(--gold),#F07820);color:white;border-color:transparent}
.puzzle-content{min-height:200px}
.pz-game{display:none}
.pz-game.on{display:block}
/* Color puzzle */
.cpuz{text-align:center}
.cpuz-q{color:white;font-size:1.2rem;font-weight:800;margin-bottom:1.5rem}
.cpuz-opts{display:flex;gap:1rem;justify-content:center;flex-wrap:wrap}
.cpuz-opt{
  width:70px;height:70px;border-radius:18px;border:3px solid transparent;
  cursor:pointer;transition:all 0.25s;font-size:1.5rem;
  display:flex;align-items:center;justify-content:center;
}
.cpuz-opt:hover{transform:scale(1.1);border-color:white}
.cpuz-opt.correct{border-color:#06D6A0;box-shadow:0 0 20px rgba(6,214,160,0.6);animation:correctBounce 0.5s ease}
.cpuz-opt.wrong{border-color:#F45B69;animation:wrongShake 0.4s ease}
@keyframes correctBounce{0%,100%{transform:scale(1)}50%{transform:scale(1.2)}}
@keyframes wrongShake{0%,100%{transform:translateX(0)}25%{transform:translateX(-8px)}75%{transform:translateX(8px)}}
.pz-score{
  color:var(--gold2);font-size:0.9rem;font-weight:800;
  text-align:center;margin-top:1.2rem;
}
/* Pattern puzzle */
.patpuz{text-align:center}
.pat-q{color:white;font-size:1rem;font-weight:700;margin-bottom:1.2rem}
.pat-seq{display:flex;gap:0.8rem;justify-content:center;align-items:center;flex-wrap:wrap;margin-bottom:1.5rem}
.pat-item{
  width:55px;height:55px;border-radius:14px;
  display:flex;align-items:center;justify-content:center;font-size:1.6rem;
}
.pat-item.known{background:rgba(255,255,255,0.1)}
.pat-item.unknown{
  background:rgba(255,255,255,0.05);
  border:2px dashed rgba(245,166,35,0.5);
  font-size:1.2rem;color:rgba(255,255,255,0.3);
}
.pat-opts{display:flex;gap:0.7rem;justify-content:center;flex-wrap:wrap}
.pat-opt{
  width:55px;height:55px;border-radius:14px;
  background:rgba(255,255,255,0.08);border:2px solid rgba(255,255,255,0.1);
  cursor:pointer;font-size:1.6rem;transition:all 0.25s;
  display:flex;align-items:center;justify-content:center;
}
.pat-opt:hover{border-color:var(--gold);background:rgba(245,166,35,0.1)}
/* Memory puzzle */
.mempuz{text-align:center}
.mem-q{color:white;font-size:1rem;font-weight:700;margin-bottom:1.2rem}
.mem-grid{
  display:grid;grid-template-columns:repeat(4,1fr);
  gap:0.6rem;max-width:320px;margin:0 auto 1rem;
}
.mem-card{
  aspect-ratio:1;border-radius:12px;
  background:rgba(255,255,255,0.08);border:2px solid rgba(255,255,255,0.1);
  cursor:pointer;font-size:1.4rem;
  display:flex;align-items:center;justify-content:center;
  transition:all 0.3s;position:relative;transform-style:preserve-3d;
}
.mem-card.flipped,.mem-card.matched{background:rgba(255,255,255,0.12);border-color:var(--teal3)}
.mem-card.matched{background:rgba(6,214,160,0.15);border-color:var(--mint)}

/* ===== PARENT GUIDES ===== */
#guides{background:var(--warm)}
.guides-grid{display:grid;grid-template-columns:1fr 1fr;gap:2rem;max-width:1100px;margin:0 auto}
.guide-card{
  background:white;border-radius:24px;
  border:1px solid var(--border);overflow:hidden;
  transition:all 0.35s;
}
.guide-card:hover{transform:translateY(-5px);box-shadow:0 15px 40px rgba(10,92,92,0.1)}
.guide-head{
  padding:1.5rem 2rem;
  display:flex;align-items:center;gap:1rem;
}
.gh1{background:linear-gradient(135deg,var(--teal),var(--teal3))}
.gh2{background:linear-gradient(135deg,#F07820,var(--gold))}
.gh3{background:linear-gradient(135deg,var(--rose),#FF8FA3)}
.gh4{background:linear-gradient(135deg,var(--mint),#00B37E)}
.guide-head-icon{font-size:2rem;flex-shrink:0}
.guide-head h3{color:white;font-size:1rem;font-weight:900}
.guide-head p{color:rgba(255,255,255,0.8);font-size:0.78rem;margin-top:2px}
.guide-body{padding:1.5rem 2rem}
.guide-steps{display:flex;flex-direction:column;gap:0.8rem}
.gs{
  display:flex;align-items:flex-start;gap:12px;
  padding:0.8rem;border-radius:12px;
  background:var(--cream);
  border-right:3px solid var(--teal3);
  transition:all 0.25s;cursor:pointer;
}
.gs:hover{background:var(--light);transform:translateX(-3px)}
.gs-num{
  width:26px;height:26px;border-radius:8px;
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  color:white;font-size:0.75rem;font-weight:900;
  display:flex;align-items:center;justify-content:center;flex-shrink:0;
}
.gs-txt h5{font-size:0.88rem;font-weight:800;color:var(--text);margin-bottom:2px}
.gs-txt p{font-size:0.78rem;color:var(--gray);line-height:1.6}
.guide-expand{display:none;padding:0 2rem 1.5rem}
.ge-content{
  background:var(--light);border-radius:14px;padding:1.2rem;
  font-size:0.85rem;color:var(--text);line-height:1.9;
  border-right:3px solid var(--gold);
}
.guide-toggle{
  display:block;text-align:center;
  padding:0.7rem;border-top:1px solid var(--border);
  color:var(--teal);font-size:0.82rem;font-weight:700;cursor:pointer;
  transition:all 0.2s;background:none;border-left:none;border-right:none;border-bottom:none;
  width:100%;font-family:var(--ff);
}
.guide-toggle:hover{background:var(--light);color:var(--teal2)}

/* ===== ASSESSMENT ===== */
#assess{background:white}
.assess-shell{max-width:680px;margin:0 auto}
.assess-box{
  background:linear-gradient(135deg,var(--cream),var(--warm));
  border:2px solid rgba(10,92,92,0.15);border-radius:28px;padding:3rem;
  position:relative;overflow:hidden;
}
.assess-box::before{
  content:'';position:absolute;top:-60px;left:-60px;
  width:200px;height:200px;
  background:radial-gradient(circle,rgba(10,92,92,0.06),transparent 70%);
  border-radius:50%;
}
.a-start{text-align:center}
.a-start p{color:var(--gray);font-size:0.92rem;line-height:1.9;max-width:450px;margin:0 auto 2rem}
.qprog{background:#E5F0F0;border-radius:50px;height:7px;margin-bottom:2rem;overflow:hidden}
.qbar{height:100%;background:linear-gradient(135deg,var(--teal),var(--teal3));border-radius:50px;transition:width 0.5s ease;width:0}
.q-step{display:none}
.q-step.on{display:block}
.qn{font-size:0.75rem;font-weight:800;color:var(--teal3);margin-bottom:0.4rem}
.qt{font-size:1.05rem;font-weight:800;color:var(--text);margin-bottom:1.5rem;line-height:1.5}
.qopts{display:flex;flex-direction:column;gap:0.7rem}
.qo{
  background:white;border:2px solid #E5E9E9;border-radius:14px;
  padding:0.85rem 1.1rem;cursor:pointer;text-align:right;
  font-family:var(--ff);font-size:0.88rem;font-weight:600;color:var(--text);
  transition:all 0.25s;display:flex;align-items:center;gap:10px;
}
.qo:hover{border-color:var(--teal3);background:var(--light);transform:translateX(-3px)}
.qo.picked{border-color:var(--teal);background:linear-gradient(135deg,#E8F5F5,#F0FAFA);color:var(--teal)}
.qo-em{font-size:1.1rem;width:28px;text-align:center;flex-shrink:0}
.a-nav{display:flex;justify-content:space-between;align-items:center;margin-top:1.8rem}
.a-back{
  background:transparent;border:2px solid var(--border);border-radius:50px;
  padding:0.65rem 1.4rem;font-family:var(--ff);font-size:0.88rem;
  font-weight:700;color:var(--gray);cursor:pointer;transition:all 0.3s;
}
.a-back:hover{border-color:var(--gray);color:var(--text)}
.qcount{font-size:0.78rem;color:var(--gray);font-weight:700}
.a-next{
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  border:none;border-radius:50px;padding:0.65rem 1.8rem;
  font-family:var(--ff);font-size:0.88rem;font-weight:800;color:white;
  cursor:pointer;transition:all 0.3s;box-shadow:0 4px 14px rgba(10,92,92,0.3);
}
.a-next:hover:not(:disabled){transform:translateY(-2px);box-shadow:0 7px 20px rgba(10,92,92,0.4)}
.a-next:disabled{opacity:0.4;cursor:default}
.a-result{display:none;text-align:center}
.ar-icon{font-size:3.5rem;margin-bottom:0.8rem;display:block}
.ar-title{font-size:1.3rem;font-weight:900;color:var(--text);margin-bottom:0.8rem}
.ar-desc{color:var(--gray);font-size:0.9rem;line-height:1.9;margin-bottom:1.5rem}
.ar-tags{display:flex;flex-wrap:wrap;gap:0.5rem;justify-content:center;margin-bottom:1.8rem}
.art{padding:0.4rem 1rem;border-radius:50px;font-size:0.78rem;font-weight:800}
.art-w{background:#FEF3C7;color:#92400E}
.art-i{background:#E0F2FE;color:#0C4A6E}
.art-s{background:#D1FAE5;color:#065F46}

/* ===== CLASSES ===== */
#classes{background:var(--light)}
.grade-tabs{display:flex;flex-wrap:wrap;gap:0.5rem;justify-content:center;margin-bottom:2.5rem}
.gtab{
  padding:0.45rem 1.1rem;border-radius:50px;
  border:2px solid rgba(10,92,92,0.15);background:transparent;
  font-family:var(--ff);font-size:0.8rem;font-weight:700;color:var(--gray);
  cursor:pointer;transition:all 0.25s;
}
.gtab.on,.gtab:hover{
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  color:white;border-color:transparent;
  box-shadow:0 4px 14px rgba(10,92,92,0.3);
}
.gpanels{max-width:1100px;margin:0 auto}
.gpanel{display:none}
.gpanel.on{display:block}
.grade-head{
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  border-radius:18px;padding:1.3rem 1.8rem;color:white;
  margin-bottom:1.3rem;display:flex;align-items:center;gap:1rem;
}
.gh-ic{font-size:2rem}
.grade-head h3{font-size:1.1rem;font-weight:900}
.grade-head p{font-size:0.82rem;opacity:0.85;margin-top:2px}
.subjs{display:grid;grid-template-columns:repeat(auto-fill,minmax(175px,1fr));gap:0.9rem}
.sj{
  background:white;border-radius:14px;padding:1.1rem;
  border:1px solid var(--border);transition:all 0.3s;cursor:pointer;
}
.sj:hover{transform:translateY(-4px);box-shadow:0 10px 28px rgba(10,92,92,0.1);border-color:rgba(10,92,92,0.2)}
.sj-ic{font-size:1.7rem;margin-bottom:0.5rem;display:block}
.sj h4{font-size:0.85rem;font-weight:800;color:var(--text);margin-bottom:0.2rem}
.sj p{font-size:0.72rem;color:var(--gray)}
.sjb{display:inline-block;margin-top:0.4rem;padding:0.18rem 0.55rem;border-radius:50px;font-size:0.66rem;font-weight:800}
.sjb-f{background:#D1FAE5;color:#065F46}
.sjb-a{background:#FEF3C7;color:#92400E}

/* ===== REGISTER ===== */
#register{background:linear-gradient(135deg,var(--cream) 0%,var(--warm) 100%)}
.reg-shell{max-width:820px;margin:0 auto}
.reg-box{
  background:white;border-radius:28px;padding:3rem;
  box-shadow:0 20px 60px rgba(10,92,92,0.1);
  border:1px solid rgba(10,92,92,0.1);
  position:relative;overflow:hidden;
}
.reg-box::before{
  content:'';position:absolute;top:0;right:0;left:0;height:4px;
  background:linear-gradient(135deg,var(--teal),var(--teal3),var(--mint),var(--gold));
}
.fgrid{display:grid;grid-template-columns:1fr 1fr;gap:1.3rem}
.fg{display:flex;flex-direction:column;gap:6px}
.fg.full{grid-column:1/-1}
.fg label{font-size:0.85rem;font-weight:800;color:var(--text)}
.fg label span{color:var(--rose)}
.fg input,.fg select,.fg textarea{
  padding:0.8rem 1rem;border:2px solid #E5EEEE;border-radius:12px;
  font-family:var(--ff);font-size:0.88rem;color:var(--text);
  background:#FAFCFC;direction:rtl;outline:none;transition:all 0.3s;
}
.fg input:focus,.fg select:focus,.fg textarea:focus{
  border-color:var(--teal3);background:white;
  box-shadow:0 0 0 3px rgba(20,168,154,0.1);
}
.fg textarea{resize:vertical;min-height:85px}
.ckg{display:flex;flex-direction:column;gap:0.6rem;padding:0.9rem;background:#FAFCFC;border-radius:12px;border:2px solid #E5EEEE}
.ck{display:flex;align-items:center;gap:10px;cursor:pointer;font-size:0.86rem;font-weight:600;color:var(--text)}
.ck input[type=checkbox]{width:16px;height:16px;accent-color:var(--teal);cursor:pointer;flex-shrink:0;padding:0;border:none;background:none;box-shadow:none}
#regSubmitBtn{
  width:100%;padding:1rem;margin-top:1rem;
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  color:white;border:none;border-radius:14px;
  font-family:var(--ff);font-size:1rem;font-weight:900;cursor:pointer;
  box-shadow:0 6px 22px rgba(10,92,92,0.35);transition:all 0.3s;
}
#regSubmitBtn:hover{transform:translateY(-2px);box-shadow:0 10px 30px rgba(10,92,92,0.45)}
.reg-ok{display:none;text-align:center;padding:2rem 1rem}
.reg-ok .ok-ic{font-size:3.5rem;margin-bottom:0.8rem}
.reg-ok h3{font-size:1.3rem;font-weight:900;color:var(--text);margin-bottom:0.8rem}
.reg-ok p{color:var(--gray);font-size:0.9rem;line-height:1.9}

/* ===== BLOG ===== */
#blog{background:white}
.bgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:1.8rem;max-width:1200px;margin:0 auto}
.bc{
  background:var(--cream);border-radius:22px;overflow:hidden;
  border:1px solid var(--border);transition:all 0.35s;
}
.bc:hover{transform:translateY(-7px);box-shadow:0 18px 45px rgba(10,92,92,0.12);border-color:rgba(10,92,92,0.2)}
.bc-img{height:180px;display:flex;align-items:center;justify-content:center;font-size:3.5rem;position:relative}
.bi1{background:linear-gradient(135deg,#B2E5E5,#7CD5D5)}
.bi2{background:linear-gradient(135deg,#FFE5A0,#FFD060)}
.bi3{background:linear-gradient(135deg,#A0F0D5,#60E0B5)}
.bc-cat{position:absolute;top:0.9rem;right:0.9rem;background:rgba(255,255,255,0.95);color:var(--teal);padding:0.22rem 0.65rem;border-radius:50px;font-size:0.7rem;font-weight:800}
.bc-body{padding:1.4rem}
.bc-date{font-size:0.72rem;color:#9CA3AF;font-weight:700;margin-bottom:0.5rem}
.bc-body h3{font-size:0.97rem;font-weight:900;color:var(--text);margin-bottom:0.5rem;line-height:1.4}
.bc-body p{font-size:0.83rem;color:var(--gray);line-height:1.8;margin-bottom:1rem}
.bc-link{display:inline-flex;align-items:center;gap:5px;color:var(--teal);font-weight:800;font-size:0.82rem;text-decoration:none;transition:gap 0.2s}
.bc-link:hover{gap:10px}

/* ===== CONTACT STRIP ===== */
.cstrip{
  background:linear-gradient(135deg,var(--teal),var(--teal2),var(--dark));
  padding:3.5rem 4%;text-align:center;color:white;
}
.cstrip h2{font-size:1.7rem;font-weight:900;margin-bottom:0.8rem}
.cstrip p{opacity:0.8;font-size:0.95rem;margin-bottom:2rem;line-height:1.8}
.cstrip-grid{display:flex;justify-content:center;gap:1.2rem;flex-wrap:wrap}
.cc{
  background:rgba(255,255,255,0.1);
  border:1px solid rgba(255,255,255,0.2);
  border-radius:18px;padding:1.1rem 1.4rem;min-width:135px;
  transition:all 0.25s;text-decoration:none;
}
.cc:hover{background:rgba(255,255,255,0.18);transform:translateY(-3px)}
.cc-ic{font-size:1.6rem;margin-bottom:0.4rem;display:block}
.cc h4{color:white;font-weight:800;font-size:0.88rem;margin-bottom:0.2rem}
.cc p{color:rgba(255,255,255,0.7);font-size:0.78rem}

/* ===== FOOTER ===== */
footer{background:var(--dark);color:white;padding:3rem 4% 2rem}
.fgrid-ft{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:2.5rem;max-width:1200px;margin:0 auto;padding-bottom:2rem;border-bottom:1px solid rgba(255,255,255,0.08)}
.fabout{color:rgba(255,255,255,0.5);font-size:0.83rem;line-height:1.9;margin:0.8rem 0 1.2rem}
.fsocs{display:flex;gap:7px}
.fsoc{width:36px;height:36px;background:rgba(255,255,255,0.07);border-radius:9px;display:flex;align-items:center;justify-content:center;text-decoration:none;font-size:0.95rem;transition:all 0.25s}
.fsoc:hover{background:var(--teal3);transform:translateY(-2px)}
.fc h4{color:white;font-size:0.88rem;font-weight:800;margin-bottom:1rem}
.flinks{list-style:none}
.flinks li{margin-bottom:0.55rem}
.flinks a{color:rgba(255,255,255,0.45);text-decoration:none;font-size:0.83rem;transition:color 0.25s}
.flinks a:hover{color:var(--gold2)}
.fbtm{text-align:center;padding-top:1.8rem;color:rgba(255,255,255,0.3);font-size:0.8rem;max-width:1200px;margin:0 auto}
.fbtm .hp{color:var(--rose)}
.fbtm .gs{color:var(--gold2);font-weight:700}

/* ===== AI CHAT ===== */
#chatBtn{
  position:fixed;bottom:28px;left:28px;
  width:58px;height:58px;
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  border-radius:18px;border:none;font-size:1.5rem;cursor:pointer;
  box-shadow:0 5px 22px rgba(10,92,92,0.45);
  transition:all 0.3s;z-index:400;
  animation:chatPulse 4s ease-in-out infinite;
}
@keyframes chatPulse{0%,100%{box-shadow:0 5px 22px rgba(10,92,92,0.45)}50%{box-shadow:0 5px 35px rgba(10,92,92,0.65)}}
#chatWin{
  position:fixed;bottom:100px;left:28px;
  width:340px;height:490px;background:white;
  border-radius:22px;box-shadow:0 20px 60px rgba(0,0,0,0.18);
  display:none;flex-direction:column;z-index:400;
  border:1px solid rgba(10,92,92,0.15);overflow:hidden;
}
#chatWin.open{display:flex}
.ch-head{
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  padding:1rem 1.2rem;display:flex;align-items:center;gap:10px;color:white;
}
.ch-av{
  width:40px;height:40px;background:rgba(255,255,255,0.2);
  border-radius:12px;display:flex;align-items:center;justify-content:center;
  font-size:1.2rem;flex-shrink:0;
}
.ch-info h4{font-size:0.9rem;font-weight:900}
.ch-info p{font-size:0.7rem;opacity:0.85}
.ch-dot{width:7px;height:7px;background:#4ADE80;border-radius:50%;display:inline-block;margin-left:4px}
.ch-close{
  margin-right:auto;background:rgba(255,255,255,0.15);
  border:none;color:white;width:28px;height:28px;
  border-radius:7px;cursor:pointer;font-size:0.9rem;transition:all 0.2s;
  display:flex;align-items:center;justify-content:center;
}
.ch-close:hover{background:rgba(255,255,255,0.25)}
.ch-msgs{
  flex:1;overflow-y:auto;padding:1rem;
  display:flex;flex-direction:column;gap:10px;background:#F8FAFA;
}
.ch-msgs::-webkit-scrollbar{width:3px}
.ch-msgs::-webkit-scrollbar-thumb{background:var(--teal3)}
.msg{max-width:85%;padding:0.65rem 0.9rem;border-radius:14px;font-size:0.85rem;line-height:1.7}
.msg-b{background:white;color:var(--text);border-radius:4px 14px 14px 14px;box-shadow:0 2px 8px rgba(0,0,0,0.06);align-self:flex-start}
.msg-u{background:linear-gradient(135deg,var(--teal),var(--teal3));color:white;border-radius:14px 4px 14px 14px;align-self:flex-end}
.msg-t{background:white;color:var(--gray);border-radius:4px 14px 14px 14px;box-shadow:0 2px 8px rgba(0,0,0,0.06);align-self:flex-start;letter-spacing:2px}
.ch-quick{display:flex;flex-wrap:wrap;gap:5px;padding:0.6rem 0.9rem;background:#F8FAFA;border-top:1px solid #EEF3F3}
.cq{
  background:white;border:1.5px solid rgba(10,92,92,0.15);
  border-radius:50px;padding:0.3rem 0.7rem;
  font-family:var(--ff);font-size:0.7rem;font-weight:700;color:var(--teal);
  cursor:pointer;transition:all 0.2s;
}
.cq:hover{background:var(--teal);color:white;border-color:transparent}
.ch-inp-row{padding:0.7rem 0.9rem;background:white;border-top:1px solid #EEF3F3;display:flex;gap:7px}
.ch-input{
  flex:1;border:1.5px solid #DDE8E8;border-radius:10px;
  padding:0.55rem 0.8rem;font-family:var(--ff);font-size:0.85rem;
  color:var(--text);outline:none;direction:rtl;transition:border-color 0.3s;min-width:0;
}
.ch-input:focus{border-color:var(--teal3)}
.ch-send{
  background:linear-gradient(135deg,var(--teal),var(--teal3));
  border:none;border-radius:9px;width:36px;height:36px;color:white;
  cursor:pointer;font-size:0.95rem;transition:all 0.2s;flex-shrink:0;
  display:flex;align-items:center;justify-content:center;
}
.ch-send:hover{transform:scale(1.1)}

/* ===== SCROLL TOP ===== */
#sTop{
  position:fixed;bottom:28px;right:28px;
  width:44px;height:44px;background:var(--teal);color:white;
  border:none;border-radius:12px;font-size:1rem;cursor:pointer;
  box-shadow:0 4px 15px rgba(10,92,92,0.35);
  transition:all 0.3s;display:none;z-index:400;
}
#sTop.show{display:flex;align-items:center;justify-content:center}
#sTop:hover{background:var(--teal3);transform:translateY(-3px)}

/* ===== RESPONSIVE ===== */
@media(max-width:1000px){
  .hero-visual{display:none}
  .guides-grid{grid-template-columns:1fr}
  .fgrid-ft{grid-template-columns:1fr 1fr}
}
@media(max-width:700px){
  .nav-ul{display:none}
  .hbg{display:flex}
  .fgrid{grid-template-columns:1fr}
  .fgrid-ft{grid-template-columns:1fr}
  .hero{padding:110px 5% 60px}
  section{padding:60px 5%}
  #chatWin{width:calc(100vw - 36px);left:18px}
  .assess-box,.reg-box,.puzzle-wrap{padding:1.8rem}
  .hero-stats{gap:1.2rem}
  .sup-strip{flex-direction:column;gap:1rem}
}
@media(max-width:480px){
  .grade-tabs{gap:0.35rem}
  .gtab{font-size:0.75rem;padding:0.38rem 0.85rem}
  .mem-grid{grid-template-columns:repeat(3,1fr)}
}
</style>
</head>
<body>

<!-- ===================== LOCK ===================== -->
<div id="lockScreen">
  <div class="lock-particles" id="lparts"></div>

  <div class="lock-logo-wrap">
    <!-- LOGO SVG -->
    <svg class="lock-logo-svg" width="90" height="90" viewBox="0 0 90 90" fill="none">
      <circle cx="45" cy="45" r="44" fill="rgba(245,166,35,0.1)" stroke="rgba(245,166,35,0.3)" stroke-width="1"/>
      <!-- House -->
      <path d="M22 52 L45 30 L68 52 L68 72 L22 72 Z" fill="url(#lg1)" opacity="0.9"/>
      <!-- Door -->
      <rect x="37" y="56" width="16" height="16" rx="4" fill="rgba(255,255,255,0.3)"/>
      <!-- Window left -->
      <rect x="26" y="55" width="9" height="9" rx="3" fill="rgba(255,255,255,0.4)"/>
      <!-- Window right -->
      <rect x="55" y="55" width="9" height="9" rx="3" fill="rgba(255,255,255,0.4)"/>
      <!-- Star top -->
      <circle cx="45" cy="23" r="5" fill="url(#lg2)"/>
      <path d="M45 16 L46.5 21 L52 21 L47.5 24.5 L49 29.5 L45 26 L41 29.5 L42.5 24.5 L38 21 L43.5 21 Z" fill="url(#lg2)" opacity="0.9"/>
      <!-- Chimney -->
      <rect x="52" y="36" width="6" height="12" rx="2" fill="url(#lg1)" opacity="0.8"/>
      <defs>
        <linearGradient id="lg1" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#F5A623"/>
          <stop offset="100%" stop-color="#F07820"/>
        </linearGradient>
        <linearGradient id="lg2" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#FFD166"/>
          <stop offset="100%" stop-color="#F5A623"/>
        </linearGradient>
      </defs>
    </svg>
    <div class="lock-brand">مالی جیری</div>
    <div class="lock-tagline">ماڵی داهێنان و بەهرە — بۆ مندالانی پێداویستی تایبەت</div>
  </div>

  <div class="lock-pin-wrap">
    <div class="lock-pin-label">🔑 کۆدی زانینەکە بنووسە</div>
    <div class="lock-dots">
      <div class="ld" id="d0"></div>
      <div class="ld" id="d1"></div>
      <div class="ld" id="d2"></div>
      <div class="ld" id="d3"></div>
    </div>
    <div class="lock-input-row">
      <span>🔒</span>
      <input type="password" id="lockInput" placeholder="کۆدەکە بنووسە..." maxlength="4">
    </div>
    <button id="lockBtn">چوونەژوورەوە ✨</button>
    <div id="lockErr">❌ کۆدەکە هەڵەیە، دووبارە هەوڵبدەرەوە</div>
  </div>
  <div class="lock-hint">تەنها بۆ خێزانی تۆمارکراو و دامەزراوەکان</div>
</div>

<!-- ===================== MAIN SITE ===================== -->
<div id="mainSite" style="display:none">

<!-- NAV -->
<nav id="navbar">
  <a href="#home" class="logo-link">
    <!-- Mini Logo SVG -->
    <svg class="logo-svg" width="44" height="44" viewBox="0 0 44 44" fill="none">
      <rect width="44" height="44" rx="14" fill="url(#nl1)"/>
      <path d="M8 24 L22 12 L36 24 L36 36 L8 36 Z" fill="rgba(255,255,255,0.9)"/>
      <rect x="17" y="27" width="10" height="9" rx="3" fill="url(#nl1)" opacity="0.8"/>
      <circle cx="22" cy="10" r="4" fill="#FFD166"/>
      <path d="M22 5 L23.2 8.8 L27.3 8.8 L24 11.2 L25.2 15 L22 12.6 L18.8 15 L20 11.2 L16.7 8.8 L20.8 8.8 Z" fill="#FFD166"/>
      <defs>
        <linearGradient id="nl1" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#0A5C5C"/><stop offset="100%" stop-color="#14A89A"/>
        </linearGradient>
      </defs>
    </svg>
    <div class="logo-txt">
      <div class="ln">مالی جیری</div>
      <div class="ls">ماڵی داهێنان و بەهرە</div>
    </div>
  </a>
  <ul class="nav-ul" id="navLinks">
    <li><a href="#about">دەربارەمان</a></li>
    <li><a href="#talent">داهێنان</a></li>
    <li><a href="#guides">ڕاهێنانی دایکباب</a></li>
    <li><a href="#assess">هەلسەنگاندن</a></li>
    <li><a href="#classes">پۆلەکان</a></li>
    <li><a href="#register" class="nav-cta">تۆمارکردن 🌟</a></li>
  </ul>
  <button class="hbg" id="hbgBtn"><span></span><span></span><span></span></button>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-pattern"></div>
  <div class="hero-blob1"></div>
  <div class="hero-blob2"></div>
  <div class="hero-content">
    <div class="hero-badge">🌈 ناوەندی پشتگیری تایبەتی مندالان</div>
    <h1>مالی جیری <br><span class="hl">ماڵی بەهرە و داهێنان</span></h1>
    <p>ئێمە باوەڕمان بەوەیە کە هەموو مندالێک بەهرە و رووناکییەکی تایبەتی خۆی هەیە. کارمان ئەوەیە ئەو بەهرەیە بدۆزینەوە و بیگەشێنین.</p>
    <div class="hero-btns">
      <a href="#register" class="btn-teal">🌟 تۆمارکردنی مندال</a>
      <a href="#talent" class="btn-gold">🎯 دۆزینەوەی بەهرە</a>
      <a href="#assess" class="btn-ghost">🔍 هەلسەنگاندن</a>
    </div>
    <div class="hero-stats">
      <div><div class="st-n">+150</div><div class="st-l">مندالی تۆمارکراو</div></div>
      <div><div class="st-n">15</div><div class="st-l">پسپۆڕ و مامۆستا</div></div>
      <div><div class="st-n">+200</div><div class="st-l">خێز پشتگیریکراو</div></div>
      <div><div class="st-n">٧+</div><div class="st-l">ساڵی ئەزموون</div></div>
    </div>
  </div>
  <div class="hero-visual">
    <div class="hv-main">🧒</div>
    <div class="hv-float"><span class="hv-dot dc-mint"></span>داهێنان دۆزرایەوە</div>
    <div class="hv-float"><span class="hv-dot dc-gold"></span>بەهرە گەشەکرد</div>
    <div class="hv-float"><span class="hv-dot dc-teal"></span>AI بەکوردی</div>
  </div>
</section>

<!-- SUPERVISOR STRIP -->
<div class="sup-strip">
  <div class="sup-card">
    <div class="sup-avatar">👩‍💼</div>
    <div class="sup-info">
      <h4>گیلاس جمال</h4>
      <p>سەرپەرشتیاری سایت و ناوەندی مالی جیری</p>
    </div>
  </div>
  <div class="sup-phones">
    <a href="tel:07702446098" class="sup-phone">
      <span>📞</span><span>07702446098</span>
    </a>
    <a href="tel:07748180674" class="sup-phone">
      <span>📱</span><span>07748180674</span>
    </a>
  </div>
</div>

<!-- ABOUT -->
<section id="about" style="background:white">
  <div class="s-hd">
    <div class="s-badge">⭐ کێین ئێمە</div>
    <h2>مالی جیری — <span class="hl">ماڵی بەهرە و داهێنان</span></h2>
    <p>لە ٢٠١٨ەوە تیمی پسپۆڕمان ئامادەیە مندالانی پێداویستی تایبەت و خێزانەکانیان یارمەتی بدات بەبێ کۆسپ</p>
  </div>
  <div class="prog-grid">
    <div class="pc"><div class="pc-icon pci1">🧩</div><h3>ئۆتیزم ASD</h3><p>بەرنامەی ABA و درمانی جەستەیی بۆ مندالانی ئۆتیزم بۆ پەرەدانی کارایی کۆمەڵایەتی و خودکاریی ڕووژانە.</p><div class="ptags"><span class="ptag">ABA تراپی</span><span class="ptag">سۆشیال سکیلز</span><span class="ptag">ڕووتین</span></div></div>
    <div class="pc"><div class="pc-icon pci2">🗣️</div><h3>قسەکردن و زمان</h3><p>یارمەتی مندالانی گرفتی قسە، دەنگوژم، دواکەوتنی زمانی، و کامبارستن بە شێوازی سیستماتیکی.</p><div class="ptags"><span class="ptag">دەنگشناسی</span><span class="ptag">زمانشناسی</span><span class="ptag">گفتوگۆ</span></div></div>
    <div class="pc"><div class="pc-icon pci3">🧠</div><h3>ADHD و مێشک</h3><p>پشتگیری مندالانی ADHD، گرفتی خوێندن، نووسین و چاوداری بە ڕێبازی نوێ و کارا.</p><div class="ptags"><span class="ptag">ADHD</span><span class="ptag">فێربوون</span><span class="ptag">Sensory</span></div></div>
    <div class="pc"><div class="pc-icon pci4">🦽</div><h3>فرەجولە CP</h3><p>فیزیۆتراپی، ئۆکیۆپێشنال تراپی، و ئامرازی پشتگیری بۆ زیادکردنی توانا و سەربەخۆیی.</p><div class="ptags"><span class="ptag">فیزیۆتراپی</span><span class="ptag">مۆبیلیتی</span><span class="ptag">ئامرازی پشتگیری</span></div></div>
    <div class="pc"><div class="pc-icon pci5">🎨</div><h3>ئارت و موزیک تراپی</h3><p>بە هونەر، موزیک، و یاری داهێنانەرانە مندالان ئەستەمیژەکانیان دەردەبڕن و بەهرەکانیان دەگەشێنن.</p><div class="ptags"><span class="ptag">هونەری ڕەنگ</span><span class="ptag">موزیک</span><span class="ptag">یاری داهێنەر</span></div></div>
    <div class="pc"><div class="pc-icon pci6">👨‍👩‍👧</div><h3>پشتگیری خێزان</h3><p>ڕاهێنانی دایکبابان، تێگەیشتن لە پێداویستی مندال، و پشتگیری ئەسایی لە ماڵ.</p><div class="ptags"><span class="ptag">ڕاهێنانی دایکباب</span><span class="ptag">ئاگادارکردنەوە</span><span class="ptag">پشتگیری ئەسایی</span></div></div>
  </div>
</section>

<!-- TALENT DISCOVERY -->
<section id="talent">
  <div class="talent-intro">
    <div class="s-badge">🌟 دۆزینەوەی بەهرە</div>
    <h2>بەهرەی مندالەکەت <span class="hl">بدۆزەوە</span></h2>
    <p>هەموو مندالێک بەهرەی تایبەتی خۆی هەیە. ئێمە لە ڕێگای یاری، پازڵ و چالاکیەکانی داهێنانەوە بەهرەکانی دەدۆزینەوە</p>
  </div>

  <div class="talent-areas">
    <div class="ta"><span class="ta-icon">🎨</span><h4>هونەر و ڕەنگ</h4><p>ڕەنگکردن، کڵاشکردن، دیزاین و داهێنانی بصری</p><span class="ta-badge tb-pop">🔥 بایەخ</span></div>
    <div class="ta"><span class="ta-icon">🎵</span><h4>موزیک و دەنگ</h4><p>ئامێر، گۆرانی، ڕیتم و حەساسیەتی دەنگی</p><span class="ta-badge tb-new">✨ نوێ</span></div>
    <div class="ta"><span class="ta-icon">🔢</span><h4>ژمارە و مەنتق</h4><p>پازڵی ژمارە، ڕیاضیات و بیرکردنەوەی مەنتقی</p></div>
    <div class="ta"><span class="ta-icon">📖</span><h4>زمان و چیرۆک</h4><p>خوێندنەوە، نووسین، چیرۆک و داستانسازی</p></div>
    <div class="ta"><span class="ta-icon">🤸</span><h4>جەستە و حەرکەت</h4><p>ورزش، یاری و ئازادیی جەستەیی</p><span class="ta-badge tb-pop">💪 تایبەت</span></div>
    <div class="ta"><span class="ta-icon">🔬</span><h4>زانست و دۆزینەوە</h4><p>کنجکاوی، تاقیکردنەوە و فێربوونی عیلمی</p></div>
  </div>

  <!-- Interactive Puzzles -->
  <div class="puzzle-wrap">
    <div class="puzzle-title">🧩 یاری پازڵی تایبەت — بەهرەی مندالت بدۆزەوە</div>
    <div class="puzzle-sub">یەکێک لە یارییەکان هەڵبژێرە — هەر جۆرێک بەشێکی جیاوازی مەغزی مندال دەسنجێت</div>
    <div class="puzzle-tabs">
      <button class="pt on" data-puz="color">🎨 ڕەنگ و هونەر</button>
      <button class="pt" data-puz="pattern">🔢 شێوەو ئەلگۆ</button>
      <button class="pt" data-puz="memory">🧠 بیرومانەوە</button>
    </div>
    <div class="puzzle-content">

      <!-- Color Puzzle -->
      <div class="pz-game on" id="pz-color">
        <div class="cpuz">
          <div class="cpuz-q" id="cpuz-q">⏳ ئامادەدەکرێت...</div>
          <div class="cpuz-opts" id="cpuz-opts"></div>
          <div class="pz-score" id="cpuz-score"></div>
        </div>
      </div>

      <!-- Pattern Puzzle -->
      <div class="pz-game" id="pz-pattern">
        <div class="patpuz">
          <div class="pat-q" id="pat-q">دواتر کامە؟ شێوەکە تەواو بکە</div>
          <div class="pat-seq" id="pat-seq"></div>
          <div class="pat-opts" id="pat-opts"></div>
          <div class="pz-score" id="pat-score"></div>
        </div>
      </div>

      <!-- Memory Puzzle -->
      <div class="pz-game" id="pz-memory">
        <div class="mempuz">
          <div class="mem-q">🧠 ڕووکارەکان لەبیربکە — دووجار کلیک بکە جووتەکان بدۆزەوە</div>
          <div class="mem-grid" id="mem-grid"></div>
          <div class="pz-score" id="mem-score"></div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- PARENT GUIDES -->
<section id="guides">
  <div class="s-hd">
    <div class="s-badge">📚 ڕاهێنانی هەنگاوبەهەنگاو</div>
    <h2>ڕێنمای <span class="hl">دایکبابان</span></h2>
    <p>هەر ڕاهێنانێک بە هەنگاوی ئاسان نووسراوە تا دایکبابی نەخوێنەوارش بتوانێت بیخوێنێتەوە و جێی بخات</p>
  </div>
  <div class="guides-grid">

    <div class="guide-card">
      <div class="guide-head gh1">
        <span class="guide-head-icon">🧩</span>
        <div><h3>چۆن مندالی ئۆتیزم یارمەتی بدەم لە ماڵ</h3><p>٧ هەنگاوی ڕووژانە — بۆ دایکبابان</p></div>
      </div>
      <div class="guide-body">
        <div class="guide-steps">
          <div class="gs"><div class="gs-num">١</div><div class="gs-txt"><h5>ڕووتینی ئاسایی دروست بکە</h5><p>هەموو ڕوژ لە هەمان کات خواردن، یاری، و خەو بکە</p></div></div>
          <div class="gs"><div class="gs-num">٢</div><div class="gs-txt"><h5>بەهێستی ووشەی کەم بەکاربهێنە</h5><p>ڕستەی کورت و ئاسان قسە بکە — نەخوازرێ زیاتر</p></div></div>
          <div class="gs"><div class="gs-num">٣</div><div class="gs-txt"><h5>کاتی هەستیاری بناسە</h5><p>کاتێ بیهیج دەبێت، ئارام بە — قوڕ مەبە</p></div></div>
          <div class="gs"><div class="gs-num">٤</div><div class="gs-txt"><h5>پاداشتی بچووک بدە</h5><p>هەر شتی باشی کرد، پیازیان پێ بکە</p></div></div>
          <div class="gs"><div class="gs-num">٥</div><div class="gs-txt"><h5>پەیوەندی چاوی دامەزرێنە</h5><p>کاتی قسەکردن، بوو بۆ ئاستی چاوی مندال</p></div></div>
        </div>
      </div>
      <div class="guide-expand" id="ge1">
        <div class="ge-content">📌 تێبینی گرینگ: مندالی ئۆتیزم لە ژینگەی ئارام باشتر گەشە دەکات. هەموو گۆڕانێک بە کەم کەم بکە. ئەگەر مندالەکەت ناڕەحەت بوو، هەوڵ مەدە زیاتر قسەی لێ بکەیتەوە — تەنها ئارامی دە و پشتگیریش بکە.<br><br>💡 یارمەتی زیاتر: بۆ زانیاری زیاتر پەیوەندی بکە بە گیلاس جمال — 07702446098</div>
      </div>
      <button class="guide-toggle" data-exp="ge1">زیاتر بخوێنەوە ▾</button>
    </div>

    <div class="guide-card">
      <div class="guide-head gh2">
        <span class="guide-head-icon">🗣️</span>
        <div><h3>چۆن قسەکردنی مندالم بگەشێنم</h3><p>٦ ڕووش بۆ دایکبابان</p></div>
      </div>
      <div class="guide-body">
        <div class="guide-steps">
          <div class="gs"><div class="gs-num">١</div><div class="gs-txt"><h5>زیاتر قسەی پێوە بکە</h5><p>کاتی یاری، خواردن، حەمام — بەردەوام قسە بکە</p></div></div>
          <div class="gs"><div class="gs-num">٢</div><div class="gs-txt"><h5>کتێب و وێنە نیشانی بدە</h5><p>هەر شوێنێک بتوانی وێنەی شت نیشانیان بدە و ناوی بگە</p></div></div>
          <div class="gs"><div class="gs-num">٣</div><div class="gs-txt"><h5>گۆرانیەکانی کوردی بگێڕە</h5><p>مندالان لە ڕێگای گۆرانیەوە خێراتر ووشە فێر دەبن</p></div></div>
          <div class="gs"><div class="gs-num">٤</div><div class="gs-txt"><h5>چاوەڕێ بکە وەڵامی بدات</h5><p>پرسیار بکە و دوو خولەک چاوەڕێ بکە — هەڵ مەدە</p></div></div>
          <div class="gs"><div class="gs-num">٥</div><div class="gs-txt"><h5>هەڵەکانی ڕاست مەکەرەوە</h5><p>ئەگەر هەڵەی گوتن، باشەکەی خۆت بگەرێوە — ئازاری مەدە</p></div></div>
        </div>
      </div>
      <div class="guide-expand" id="ge2">
        <div class="ge-content">📌 تێبینی گرینگ: دواکەوتنی قسەکردن باوە و چارەسەری باشی هەیە. زیاتر ئاهەنگی موزیک و ڕیتم بەکاربهێنە — مەغزی مندال بۆ دەنگ زیاتر هەستیارە.<br><br>🎵 تاکتیکی زیاتر: هەموو شتێک بدە ناوی بنووسیت بۆ سەری — بۆ نموونە "ئەمە سیب" "ئەمە بەرپۆش" — لە ماڵ دا بنووسیت و بکەرە سەرووی هەر شتێک.</div>
      </div>
      <button class="guide-toggle" data-exp="ge2">زیاتر بخوێنەوە ▾</button>
    </div>

    <div class="guide-card">
      <div class="guide-head gh3">
        <span class="guide-head-icon">🧠</span>
        <div><h3>مندالی ADHD لە ماڵ — چۆن یارمەتیی بدەم</h3><p>٥ هەنگاوی گرینگ</p></div>
      </div>
      <div class="guide-body">
        <div class="guide-steps">
          <div class="gs"><div class="gs-num">١</div><div class="gs-txt"><h5>کاتی خوێندن کورت بکە</h5><p>١٥ خولەک خوێندن، ٥ خولەک پشوو — نەبێت زیاتر</p></div></div>
          <div class="gs"><div class="gs-num">٢</div><div class="gs-txt"><h5>شوێنی ئارام دیاری بکە</h5><p>ژوورێکی بێ تەلەویزیۆن و شه‌ڕ و گوێست بۆ خوێندن</p></div></div>
          <div class="gs"><div class="gs-num">٣</div><div class="gs-txt"><h5>کاری دەستیی زیاد بکە</h5><p>پازڵ، ڕەنگکردن، ئامێر — مەغز ئارامتر دەبێت</p></div></div>
          <div class="gs"><div class="gs-num">٤</div><div class="gs-txt"><h5>لیستی کاری ڕووژانە</h5><p>وێنەی هەر کاری بنووسە — ئەمڕۆ چی دەکەم</p></div></div>
          <div class="gs"><div class="gs-num">٥</div><div class="gs-txt"><h5>جاران باش بکەوە</h5><p>کاتێ باش ئەنجامیدا، باش پیازیت پێ بکە</p></div></div>
        </div>
      </div>
      <div class="guide-expand" id="ge3">
        <div class="ge-content">📌 تێبینی گرینگ: مندالانی ADHD کەم چاوداری ناکەن — ئەمەش هەڵەیان نییە، مەغزەکەیانە. ئەگەر دەرسی ماڵ گران دەبینیت، پەیوەندی بکە بە مامۆستای ناوەندمان — بەخۆرایی یارمەتی دەدەین.<br><br>⏰ ئامرازی مشکات: تایمەری مشکات بۆ ١٥ خولەک بخرە — کاتێ دەقەقێت "کاردا کردیت".</div>
      </div>
      <button class="guide-toggle" data-exp="ge3">زیاتر بخوێنەوە ▾</button>
    </div>

    <div class="guide-card">
      <div class="guide-head gh4">
        <span class="guide-head-icon">🌟</span>
        <div><h3>چۆن بەهرەی مندالم بدۆزمەوە</h3><p>ڕێنمایی تایبەت بۆ دایکبابان</p></div>
      </div>
      <div class="guide-body">
        <div class="guide-steps">
          <div class="gs"><div class="gs-num">١</div><div class="gs-txt"><h5>چاوی لە مندالەکەت بکەوە</h5><p>کام شتی زیاتر خۆشی دێت؟ ڕەنگ، دەنگ، یاری، کتێب؟</p></div></div>
          <div class="gs"><div class="gs-num">٢</div><div class="gs-txt"><h5>دەرفەت بدەی هەرۆران تاقی بکاتەوە</h5><p>هەفتەیەک ئارت، هەفتەیەک موزیک، هەفتەیەک ورزش</p></div></div>
          <div class="gs"><div class="gs-num">٣</div><div class="gs-txt"><h5>زیاتر لە چی دەیاتەوە؟</h5><p>ئەوەی زیاتر دەیاتەوە، بەهرەکەیە</p></div></div>
          <div class="gs"><div class="gs-num">٤</div><div class="gs-txt"><h5>پاداشتی وەرگرتن بۆ ئەو بەهرەیە</h5><p>دامەزرێنانی هژمونی ئاستی باشتر بۆ بەهرەکە</p></div></div>
          <div class="gs"><div class="gs-num">٥</div><div class="gs-txt"><h5>بەناوی ئامادەیان بکە</h5><p>کلاس یان گرووپی تایبەت بۆ ئەو بەهرەیەی دۆزیتەوە</p></div></div>
        </div>
      </div>
      <div class="guide-expand" id="ge4">
        <div class="ge-content">📌 تێبینی گرینگ: مندالانی پێداویستی تایبەت زۆر جار بەهرەیەکی نادیارییان هەیە کە کەس پێی ئاگادار نییە. دایکبابەکانیان زیاتر لە هەموو کەسێک دەیانزانێت — باوەڕی خۆت بکە.<br><br>🏆 قیسەی گیلاس جمال: "هەموو مندالێک ئەو پرۆژەیە ئامادە کراوە بۆ ئەوەی بەهرەکانیان بدۆزرێتەوە. پەیوەندی بکەن — ئێمە ئامادەین."</div>
      </div>
      <button class="guide-toggle" data-exp="ge4">زیاتر بخوێنەوە ▾</button>
    </div>

  </div>
</section>

<!-- ASSESSMENT -->
<section id="assess">
  <div class="s-hd">
    <div class="s-badge">🔍 هەلسەنگاندنی زیرەکانە</div>
    <h2>مندالەکەت <span class="hl">هەلسەنگاندن</span> بکە</h2>
    <p>١٢ پرسیار — وەڵام بدەرەوە و پێشنیاری پشتگیری گونجاو دەکەین</p>
  </div>
  <div class="assess-shell">
    <div class="assess-box">
      <div id="aStart" class="a-start">
        <div style="font-size:3rem;margin-bottom:0.8rem">🔍</div>
        <h3 style="font-size:1.1rem;font-weight:900;color:var(--text);margin-bottom:0.7rem">هەلسەنگاندنی ئۆنلاین</h3>
        <p>پرسیار ١٢ تایی ئامادەکراوین. وەڵام بدەرەوە و ئێمە پێشنیاری پشتگیری گونجاو دەکەین. ئەمە جێگری بیاسی پزیشکی نییە.</p>
        <button class="btn-teal" id="aStartBtn" style="margin:0 auto">🚀 دەستپێکردن</button>
      </div>
      <div id="aQuiz" style="display:none">
        <div class="qprog"><div class="qbar" id="qbar"></div></div>
        <div id="qbox"></div>
        <div class="a-nav">
          <button class="a-back" id="aBk" style="visibility:hidden">← پاشەکەوت</button>
          <span class="qcount" id="qct"></span>
          <button class="a-next" id="aNx" disabled>بەردەوام →</button>
        </div>
      </div>
      <div class="a-result" id="aResult">
        <span class="ar-icon" id="arIcon"></span>
        <div class="ar-title" id="arTitle"></div>
        <div class="ar-desc" id="arDesc"></div>
        <div class="ar-tags" id="arTags"></div>
        <div style="display:flex;gap:0.8rem;justify-content:center;flex-wrap:wrap">
          <button class="btn-ghost" id="aResetBtn">🔄 دووبارە</button>
          <a href="#register" class="btn-teal">🌟 تۆمارکردن</a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CLASSES -->
<section id="classes">
  <div class="s-hd">
    <div class="s-badge">📚 پۆلەکانی خوێندن</div>
    <h2>دەرس بۆ <span class="hl">پۆلی ١ تا ١٢</span></h2>
    <p>بەرنامەی تایبەت بۆ هەر پۆلێک — گونجاوکراوە بۆ مندالانی پێداویستی تایبەت</p>
  </div>
  <div class="grade-tabs" id="gtabs"></div>
  <div class="gpanels" id="gpanels"></div>
</section>

<!-- REGISTER -->
<section id="register">
  <div class="s-hd">
    <div class="s-badge">📝 تۆمارکردن</div>
    <h2>تۆمارکردنی <span class="hl">مندالەکەت</span></h2>
    <p>فۆرمەکە پڕبکەوە — گیلاس جمال لە ماوەی ٢٤ کاتژمێردا پەیوەندیت پێوە دەکات</p>
  </div>
  <div class="reg-shell">
    <div class="reg-box">
      <div id="regForm">
        <!-- 
          بۆ ئەوەی ئیمەیل بێتەوە:
          ١. بچۆ بۆ formspree.io
          ٢. هەژمار دروست بکە بە ئیمەیلەکەت
          ٣. فۆرم نوێ دروست بکە
          ٤. IDی فۆرمەکە بگرە (مەرجە ئومێژەیە: xrgj8kpl)
          ٥. لە خوارەوە: action="https://formspree.io/f/xrgj8kpl"
             "xrgj8kpl" بگۆڕە بۆ IDی خۆت
        -->
        <form id="theForm" action="https://formspree.io/f/YOUR_FORM_ID" data-email="gelasjamal07@gmail.com" method="POST" style="display:contents">
          <div class="fgrid">
            <div class="fg"><label>ناوی مندال <span>*</span></label><input type="text" name="child_name" placeholder="ناوی تەواوی مندال" required></div>
            <div class="fg"><label>تەمەن <span>*</span></label><input type="number" name="age" min="1" max="18" placeholder="تەمەن (ساڵ)" required></div>
            <div class="fg"><label>ناوی دایکباب <span>*</span></label><input type="text" name="parent_name" placeholder="دایک یان باپیر" required></div>
            <div class="fg"><label>ژمارەی تەلەفۆن <span>*</span></label><input type="tel" name="phone" placeholder="07__ ___ ____" dir="ltr" required></div>
            <div class="fg"><label>ئیمەیل (ئۆپشنال)</label><input type="email" name="email" placeholder="example@email.com" dir="ltr"></div>
            <div class="fg"><label>شار <span>*</span></label>
              <select name="city" required>
                <option value="">شار هەڵبژێرە...</option>
                <option>سلێمانی</option><option>هەولێر</option><option>دهۆک</option>
                <option>کەرکووک</option><option>هەڵەبجە</option><option>چوارچرا</option><option>شارەکانی تر</option>
              </select>
            </div>
            <div class="fg full"><label>جۆری پێداویستی تایبەت <span>*</span></label>
              <div class="ckg">
                <label class="ck"><input type="checkbox" name="type" value="autism"> 🧩 ئۆتیزم (ASD)</label>
                <label class="ck"><input type="checkbox" name="type" value="speech"> 🗣️ گرفتی قسەکردن</label>
                <label class="ck"><input type="checkbox" name="type" value="adhd"> 🧠 ADHD یان گرفتی فێربوون</label>
                <label class="ck"><input type="checkbox" name="type" value="cp"> 🦽 فرەجولە (CP)</label>
                <label class="ck"><input type="checkbox" name="type" value="vision"> 👁️ کەمبینی یان کەمبیستی</label>
                <label class="ck"><input type="checkbox" name="type" value="unknown"> ❓ نازانم — پێویستمە بە شیکردنەوە</label>
              </div>
            </div>
            <div class="fg full"><label>تێبینی زیاتر</label><textarea name="notes" placeholder="هەر زانیاریەکی تر دەربارەی مندالەکەت..."></textarea></div>
          </div>
          <button type="button" id="regSubmitBtn">🌟 ناردنی داواکاری تۆمارکردن</button>
        </form>
      </div>
      <div class="reg-ok" id="regOk">
        <div class="ok-ic">🎉</div>
        <h3>زۆر سوپاس! داواکاریەکەت وەرگیرا</h3>
        <p>گیلاس جمال لە ماوەی ٢٤ کاتژمێردا پەیوەندیت پێوە دەکات.<br>ژمارەکانی: <strong>07702446098</strong> — <strong>07748180674</strong><br>ئیمەیل: <strong>gelasjamal07@gmail.com</strong><br><br>بەخێربێی بۆ خێزانی مالی جیری! 🌟</p>
      </div>
    </div>
  </div>
</section>

<!-- BLOG -->
<section id="blog" style="background:white">
  <div class="s-hd">
    <div class="s-badge">📰 هەواڵ و بلۆگ</div>
    <h2>تازەترین <span class="hl">بابەت و زانیاری</span></h2>
    <p>ئاگادار بە لە زانیارییە پزیشکی و پەروەردەیییەکانمان</p>
  </div>
  <div class="bgrid">
    <div class="bc"><div class="bc-img bi1">🧩<div class="bc-cat">ئۆتیزم</div></div><div class="bc-body"><div class="bc-date">📅 ٢٠ی ئازاری ٢٠٢٥</div><h3>چۆن مندالی ئۆتیزم لە ماڵ یارمەتی بدەین؟</h3><p>ڕاهێنانی دایکبابان بۆ پشتگیری مندالی ئۆتیزم لە ژینگەی ماڵی ڕووتین...</p><a href="#" class="bc-link">زیاتر بخوێنەوە →</a></div></div>
    <div class="bc"><div class="bc-img bi2">🗣️<div class="bc-cat">قسەکردن</div></div><div class="bc-body"><div class="bc-date">📅 ٥ی نیسانی ٢٠٢٥</div><h3>نیشانەی دواکەوتنی زمانی لە مندالان</h3><p>ئەگەر مندالەکەت لە تەمەنی ٢ ساڵ کەمتر قسە دەکات، ئەم نیشانانەی بناسە...</p><a href="#" class="bc-link">زیاتر بخوێنەوە →</a></div></div>
    <div class="bc"><div class="bc-img bi3">🌟<div class="bc-cat">بەهرە</div></div><div class="bc-body"><div class="bc-date">📅 ١ی ئایاری ٢٠٢٥</div><h3>چۆن بەهرەی مندالی ئۆتیزم بدۆزینەوە؟</h3><p>ئەم مندالانە زۆر جار بەهرەیەکی نادیارییان هەیە — ئێمە چۆن دەیدۆزینەوە...</p><a href="#" class="bc-link">زیاتر بخوێنەوە →</a></div></div>
  </div>
</section>

<!-- CONTACT -->
<div class="cstrip">
  <h2>📞 پەیوەندی بکە بە مالی جیری</h2>
  <p>گیلاس جمال — سەرپەرشتیاری ناوەند — هەمیشە ئامادەیە یارمەتیت بدات</p>
  <div class="cstrip-grid">
    <a href="tel:07702446098" class="cc"><span class="cc-ic">📞</span><h4>07702446098</h4><p>گیلاس جمال</p></a>
    <a href="tel:07748180674" class="cc"><span class="cc-ic">📱</span><h4>07748180674</h4><p>خەتی دووەم</p></a>
    <a href="/cdn-cgi/l/email-protection#731a1d151c331e121f0a191a010a5d101c1e" class="cc"><span class="cc-ic">📧</span><h4>ئیمەیل</h4><p><span class="__cf_email__" data-cfemail="8de4e3ebe2cde0ece1f4e7e4fff4a3eee2e0">[email&#160;protected]</span></p></a>
    <div class="cc"><span class="cc-ic">📍</span><h4>ناونیشان</h4><p>سلێمانی، کوردستان</p></div>
    <div class="cc"><span class="cc-ic">⏰</span><h4>کاتی کار</h4><p>شەممە — پێنجشەممە</p></div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="fgrid-ft">
    <div>
      <div style="display:flex;align-items:center;gap:10px;margin-bottom:0.6rem">
        <svg width="40" height="40" viewBox="0 0 44 44" fill="none">
          <rect width="44" height="44" rx="14" fill="url(#fl1)"/>
          <path d="M8 24 L22 12 L36 24 L36 36 L8 36 Z" fill="rgba(255,255,255,0.9)"/>
          <rect x="17" y="27" width="10" height="9" rx="3" fill="url(#fl1)" opacity="0.7"/>
          <circle cx="22" cy="10" r="3" fill="#FFD166"/>
          <defs><linearGradient id="fl1" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0A5C5C"/><stop offset="100%" stop-color="#14A89A"/></linearGradient></defs>
        </svg>
        <div><div style="color:white;font-size:1.1rem;font-weight:900">مالی جیری</div><div style="color:var(--gold2);font-size:0.65rem;font-weight:700">ماڵی داهێنان و بەهرە</div></div>
      </div>
      <p class="fabout">مالی جیری بۆ پشتگیری مندالانی پێداویستی تایبەتە. ئامانجمان ئەوەیە کە هەموو مندالێک بەهرەکەی بدۆزێتەوە و گەشی بکات.</p>
      <div style="color:rgba(255,255,255,0.6);font-size:0.82rem;margin-bottom:0.8rem">سەرپەرشتیار: <strong style="color:var(--gold2)">گیلاس جمال</strong></div>
      <div class="fsocs">
        <a href="tel:07702446098" class="fsoc" title="07702446098">📞</a>
        <a href="tel:07748180674" class="fsoc" title="07748180674">📱</a>
        <a href="#" class="fsoc">📘</a>
        <a href="#" class="fsoc">📸</a>
      </div>
    </div>
    <div class="fc"><h4>🔗 لینکە گرینگەکان</h4><ul class="flinks"><li><a href="#about">دەربارەمان</a></li><li><a href="#talent">داهێنان</a></li><li><a href="#guides">ڕاهێنانی دایکباب</a></li><li><a href="#assess">هەلسەنگاندن</a></li><li><a href="#register">تۆمارکردن</a></li></ul></div>
    <div class="fc"><h4>🏥 خزمەتگوزاریەکان</h4><ul class="flinks"><li><a href="#">درمانی ئۆتیزم</a></li><li><a href="#">قسە تراپی</a></li><li><a href="#">فیزیۆتراپی</a></li><li><a href="#">ئارت تراپی</a></li><li><a href="#">پشتگیری خێزان</a></li></ul></div>
    <div class="fc"><h4>📚 سەرچاوەکان</h4><ul class="flinks"><li><a href="#">ڕاهێنانی دایکباب</a></li><li><a href="#">پازڵ و بەهرە</a></li><li><a href="#">ویدیۆ</a></li><li><a href="#">پرسیار و وەڵام</a></li></ul></div>
  </div>
  <div class="fbtm">
    <p>© ٢٠٢٥ مالی جیری — دروستکراوە بە <span class="hp">❤️</span> — سەرپەرشتیار: <span class="gs">گیلاس جمال</span></p>
  </div>
</footer>

<!-- AI CHAT -->
<button id="chatBtn" title="AI کوردی">🤖</button>
<div id="chatWin">
  <div class="ch-head">
    <div class="ch-av">🤖</div>
    <div class="ch-info">
      <h4>یارمەتیدەری AI مالی جیری</h4>
      <p><span class="ch-dot"></span>بەکوردی قسە دەکات</p>
    </div>
    <button class="ch-close">✕</button>
  </div>
  <div class="ch-msgs" id="chatMsgs">
    <div class="msg msg-b">سڵاو! 👋 من یارمەتیدەری AI ی مالی جیریم. بەکوردی قسە دەکەم بۆ یارمەتیدانی دایکبابان. هەر پرسیارێکت هەیە دەربارەی مندالانی پێداویستی تایبەت؟ 🌟</div>
  </div>
  <div class="ch-quick">
    <button class="cq" data-msg="ئۆتیزم چییە؟">ئۆتیزم چییە؟</button>
    <button class="cq" data-msg="مندالەکەم قسەی کەمە چی بکەم؟">قسەی کەم</button>
    <button class="cq" data-msg="ADHD چییە؟">ADHD</button>
    <button class="cq" data-msg="چۆن تۆمار بکەم؟">تۆمارکردن</button>
  </div>
  <div class="ch-inp-row">
    <input class="ch-input" id="chatInput" placeholder="پرسیارەکەت بنووسە...">
    <button class="ch-send">➤</button>
  </div>
</div>

<button id="sTop">↑</button>
</div><!-- /mainSite -->

<script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>
// ======== PARTICLES ========
(function(){
  const c=document.getElementById('lparts');
  if(!c)return;
  const colors=['rgba(245,166,35,0.4)','rgba(255,209,102,0.3)','rgba(255,255,255,0.15)','rgba(20,168,154,0.25)'];
  for(let i=0;i<18;i++){
    const d=document.createElement('div');
    const sz=Math.random()*8+3;
    d.className='lp';
    d.style.cssText=`width:${sz}px;height:${sz}px;left:${Math.random()*100}%;background:${colors[Math.floor(Math.random()*colors.length)]};animation-duration:${Math.random()*8+6}s;animation-delay:${Math.random()*-10}s;`;
    c.appendChild(d);
  }
})();

// ======== LOCK ========
const CODE='1234';
let lockVal='';

document.addEventListener('DOMContentLoaded',function(){
  // Lock
  var li=document.getElementById('lockInput');
  var lb=document.getElementById('lockBtn');
  if(li){li.addEventListener('input',lockType);li.addEventListener('keypress',function(e){if(e.key==='Enter')unlock();});}
  if(lb)lb.addEventListener('click',unlock);

  // Nav
  var hb=document.getElementById('hbgBtn');
  if(hb)hb.addEventListener('click',toggleNav);

  // Scroll
  window.addEventListener('scroll',function(){
    document.getElementById('sTop').classList.toggle('show',window.scrollY>400);
  });
  document.getElementById('sTop').addEventListener('click',function(){window.scrollTo({top:0,behavior:'smooth'});});

  // Chat
  var ci=document.getElementById('chatInput');
  var cs=document.querySelector('.ch-send');
  var cb=document.getElementById('chatBtn');
  var cc=document.querySelector('.ch-close');
  if(ci)ci.addEventListener('keypress',function(e){if(e.key==='Enter')sendMsg();});
  if(cs)cs.addEventListener('click',sendMsg);
  if(cb)cb.addEventListener('click',toggleChat);
  if(cc)cc.addEventListener('click',toggleChat);
  document.querySelectorAll('.cq').forEach(function(b){b.addEventListener('click',function(){quickMsg(b.getAttribute('data-msg'));});});

  // Assessment
  var asBtn=document.getElementById('aStartBtn');
  if(asBtn)asBtn.addEventListener('click',startAssess);
  var aBk=document.getElementById('aBk');
  var aNx=document.getElementById('aNx');
  if(aBk)aBk.addEventListener('click',prevQ);
  if(aNx)aNx.addEventListener('click',nextQ);
  document.addEventListener('click',function(e){
    if(e.target.classList.contains('qo')){
      var key=e.target.getAttribute('data-key');
      var val=parseInt(e.target.getAttribute('data-val'));
      selectOpt(e.target,key,val);
    }
    if(e.target.id==='aResetBtn')resetAssess();
  });

  // Puzzle tabs
  document.querySelectorAll('.pt').forEach(function(b){
    b.addEventListener('click',function(){
      document.querySelectorAll('.pt').forEach(function(x){x.classList.remove('on');});
      document.querySelectorAll('.pz-game').forEach(function(x){x.classList.remove('on');});
      b.classList.add('on');
      var g=document.getElementById('pz-'+b.getAttribute('data-puz'));
      if(g)g.classList.add('on');
    });
  });

  // Guide toggles
  document.querySelectorAll('.guide-toggle').forEach(function(b){
    b.addEventListener('click',function(){
      var exp=document.getElementById(b.getAttribute('data-exp'));
      if(!exp)return;
      var open=exp.style.display==='block';
      exp.style.display=open?'none':'block';
      b.textContent=open?'زیاتر بخوێنەوە ▾':'داخستن ▲';
    });
  });

  // Register submit
  var rsb=document.getElementById('regSubmitBtn');
  if(rsb)rsb.addEventListener('click',submitReg);

  // Build grades
  buildGrades();

  // Puzzles
  initColorPuz();
  initPatternPuz();
  initMemoryPuz();

  // Scroll anim
  initScrollAnim();
});

function lockType(){
  lockVal=document.getElementById('lockInput').value;
  for(var i=0;i<4;i++){
    var d=document.getElementById('d'+i);
    if(d)d.classList.toggle('on',i<lockVal.length);
  }
}

function unlock(){
  if(lockVal===CODE){
    var ls=document.getElementById('lockScreen');
    ls.style.opacity='0';ls.style.transition='opacity 0.6s';
    setTimeout(function(){ls.style.display='none';document.getElementById('mainSite').style.display='block';},600);
  }else{
    var err=document.getElementById('lockErr');
    if(err){err.style.display='block';setTimeout(function(){err.style.display='none';},3000);}
    document.getElementById('lockInput').value='';
    lockVal='';
    for(var i=0;i<4;i++){var d=document.getElementById('d'+i);if(d)d.classList.remove('on');}
  }
}

// ======== NAV ========
function toggleNav(){
  var nl=document.getElementById('navLinks');
  if(!nl)return;
  var open=nl.style.display==='flex';
  nl.style.display=open?'none':'flex';
  nl.style.flexDirection='column';
  nl.style.position='absolute';
  nl.style.top='62px';nl.style.right='0';nl.style.left='0';
  nl.style.background='rgba(255,253,245,0.98)';
  nl.style.padding='1rem 4%';
  nl.style.boxShadow='0 10px 30px rgba(0,0,0,0.1)';
  nl.style.gap='0.4rem';
}

// ======== COLOR PUZZLE ========
var cpScore=0,cpTotal=0;
var colorQs=[
  {q:'کامە دووەم دەبێت؟ 🔴 🔵 🔴 🔵 ___',opts:['🔴','🔵','🟢','🟡'],ans:0},
  {q:'کامەی دیکە هەیە؟ 🟡 🟡 🟢 🟡 🟡 ___',opts:['🟡','🔵','🔴','🟣'],ans:0},
  {q:'دووبارەکردنەوە: 🐱 🐶 🐱 🐶 ___',opts:['🐶','🐱','🐰','🐸'],ans:1},
  {q:'ئەلگۆکە: 🌙 ⭐ 🌙 ⭐ 🌙 ___',opts:['🌙','⭐','☀️','🌟'],ans:1},
  {q:'دووبارەکردنەوە: 🍎 🍊 🍋 🍎 🍊 ___',opts:['🍋','🍎','🍊','🫐'],ans:0},
];
var cpIdx=0;
function initColorPuz(){
  cpIdx=0;cpScore=0;cpTotal=0;
  showColorQ();
}
function showColorQ(){
  var q=colorQs[cpIdx%colorQs.length];
  var el=document.getElementById('cpuz-q');
  var oel=document.getElementById('cpuz-opts');
  var sel=document.getElementById('cpuz-score');
  if(!el)return;
  el.textContent=q.q;
  oel.innerHTML='';
  sel.textContent='';
  q.opts.forEach(function(o,i){
    var b=document.createElement('button');
    b.className='cpuz-opt';
    b.textContent=o;
    b.style.background='rgba(255,255,255,0.08)';
    b.addEventListener('click',function(){checkColor(b,i,q.ans);});
    oel.appendChild(b);
  });
}
function checkColor(btn,chosen,correct){
  cpTotal++;
  var opts=document.querySelectorAll('.cpuz-opt');
  opts.forEach(function(b){b.style.pointerEvents='none';});
  if(chosen===correct){
    cpScore++;
    btn.classList.add('correct');
    document.getElementById('cpuz-score').textContent='✅ زۆر باشە! ئەنجامەکەت: '+cpScore+'/'+cpTotal;
    setTimeout(function(){cpIdx++;showColorQ();},1400);
  }else{
    btn.classList.add('wrong');
    opts[correct].classList.add('correct');
    document.getElementById('cpuz-score').textContent='❌ هەڵەیە — وەڵامی ڕاست: '+colorQs[cpIdx%colorQs.length].opts[correct]+' | ئەنجام: '+cpScore+'/'+cpTotal;
    setTimeout(function(){cpIdx++;showColorQ();},1800);
  }
}

// ======== PATTERN PUZZLE ========
var ppScore=0,ppTotal=0;
var patterns=[
  {seq:['🔺','🔷','🔺','🔷','🔺','?'],ans:'🔷',opts:['🔷','🔺','🔸','🔹']},
  {seq:['1️⃣','2️⃣','3️⃣','4️⃣','?'],ans:'5️⃣',opts:['5️⃣','6️⃣','4️⃣','7️⃣']},
  {seq:['🌱','🌿','🌳','🌱','🌿','?'],ans:'🌳',opts:['🌳','🌱','🌷','🌻']},
  {seq:['🐣','🐥','🐔','🐣','🐥','?'],ans:'🐔',opts:['🐔','🐣','🦆','🦅']},
];
var ppIdx=0;
function initPatternPuz(){ppIdx=0;ppScore=0;ppTotal=0;showPatternQ();}
function showPatternQ(){
  var p=patterns[ppIdx%patterns.length];
  var sq=document.getElementById('pat-seq');
  var op=document.getElementById('pat-opts');
  var sc=document.getElementById('pat-score');
  if(!sq)return;
  sq.innerHTML='';sc.textContent='';
  p.seq.forEach(function(s){
    var d=document.createElement('div');
    d.className='pat-item '+(s==='?'?'unknown':'known');
    d.textContent=s;
    sq.appendChild(d);
  });
  op.innerHTML='';
  p.opts.forEach(function(o){
    var b=document.createElement('button');
    b.className='pat-opt';b.textContent=o;
    b.addEventListener('click',function(){checkPattern(o,p.ans);});
    op.appendChild(b);
  });
}
function checkPattern(chosen,correct){
  ppTotal++;
  var ops=document.querySelectorAll('.pat-opt');
  ops.forEach(function(b){b.style.pointerEvents='none';});
  if(chosen===correct){
    ppScore++;
    document.getElementById('pat-score').textContent='✅ زۆر باشە! '+ppScore+'/'+ppTotal;
    setTimeout(function(){ppIdx++;showPatternQ();},1400);
  }else{
    document.getElementById('pat-score').textContent='❌ هەڵەیە — وەڵامی ڕاست: '+correct+' | '+ppScore+'/'+ppTotal;
    setTimeout(function(){ppIdx++;showPatternQ();},1800);
  }
}

// ======== MEMORY PUZZLE ========
var memCards=[],memFlipped=[],memMatched=0,memLock=false,memMoves=0;
var memEmojis=['🦁','🐯','🦊','🐸','🦄','🐬','🦋','🌺'];
function initMemoryPuz(){
  var grid=document.getElementById('mem-grid');
  if(!grid)return;
  var pairs=memEmojis.slice(0,6);
  var deck=[...pairs,...pairs].sort(function(){return Math.random()-0.5;});
  memCards=[];memFlipped=[];memMatched=0;memLock=false;memMoves=0;
  grid.innerHTML='';
  document.getElementById('mem-score').textContent='';
  deck.forEach(function(em,i){
    var d=document.createElement('div');
    d.className='mem-card';d.setAttribute('data-em',em);d.setAttribute('data-idx',i);
    d.textContent='❓';
    d.addEventListener('click',function(){flipCard(d,em,i);});
    grid.appendChild(d);
    memCards.push({el:d,em:em,matched:false});
  });
}
function flipCard(el,em,idx){
  if(memLock||memCards[idx].matched||memFlipped.length>=2||memFlipped.indexOf(idx)>-1)return;
  el.textContent=em;el.classList.add('flipped');
  memFlipped.push(idx);
  if(memFlipped.length===2){
    memMoves++;
    memLock=true;
    var i1=memFlipped[0],i2=memFlipped[1];
    if(memCards[i1].em===memCards[i2].em){
      memCards[i1].matched=true;memCards[i2].matched=true;
      memCards[i1].el.classList.add('matched');memCards[i2].el.classList.add('matched');
      memMatched++;
      memFlipped=[];memLock=false;
      if(memMatched===6){
        document.getElementById('mem-score').textContent='🏆 بەرد بوویت! '+memMoves+' هەنگاودا تەواوت کرد!';
        setTimeout(initMemoryPuz,2500);
      }
    }else{
      setTimeout(function(){
        memCards[i1].el.textContent='❓';memCards[i1].el.classList.remove('flipped');
        memCards[i2].el.textContent='❓';memCards[i2].el.classList.remove('flipped');
        memFlipped=[];memLock=false;
      },900);
    }
  }
}

// ======== ASSESSMENT ========
var qs=[
  {q:'تەمەنی مندالەکەت چەندە؟',opts:['🍼 ١ — ٢ ساڵ','🧒 ٣ — ٥ ساڵ','👦 ٦ — ١٠ ساڵ','👨‍🎓 ١١+'],key:'age'},
  {q:'ئایا مندالەکەت لەگەڵ مندالانی تریان یاری دەکات؟',opts:['✅ بەڵێ، باش','🟡 کەمجار','🔴 کەمتر یان هیچ','❓ نازانم'],key:'social'},
  {q:'قسەکردنی مندالەکەت چۆنە؟',opts:['✅ باش','🟡 کەمێ دواکەوتووە','🔴 زۆر کەمە','🔴 بوو بەڵام وەندا'],key:'speech'},
  {q:'ئایا گۆڕانی ڕووتین گرانیان دەکات؟',opts:['✅ قبوڵ دەکات','🟡 کەمێ گران','🔴 زۆر گران','❓ نازانم'],key:'routine'},
  {q:'ئایا حەرکەتی دووبارەی کاردەکات؟',opts:['✅ نەخێر','🟡 کەمجار','🔴 زۆر','❓ نازانم'],key:'repeat'},
  {q:'تواناو دەستکاریی چۆنە؟',opts:['✅ باشە','🟡 کەمێ گران','🔴 زۆر گران','🦽 گرفتی جەستەیی هەیە'],key:'motor'},
  {q:'ئایا چاوی تریان داناتەوە؟',opts:['✅ باش','🟡 کەمجار','🔴 کەمتر','❓ نازانم'],key:'eye'},
  {q:'حەساسیەتی Sensory چۆنە؟',opts:['✅ ئاسایی','🟡 کەمێ','🔴 زۆر هەستیارە','❓ نازانم'],key:'sensory'},
  {q:'گرفتی خوێندن و نووسین لە قوتابخانە؟',opts:['✅ نەخێر','🟡 کەمێ','🔴 بەڵێ','🔵 تەمەنی نەگەیشتووە'],key:'learn'},
  {q:'کاتی بهیجانی زۆر، ئارامیان دەستێت؟',opts:['✅ بەڵێ ئاسان','🟡 کەمێ کات','🔴 نەخێر گران','🔴 هەڵمەتی دەبن'],key:'calm'},
  {q:'بەگشتی گەشەکردنی مندالەکەت؟',opts:['✅ ئاسایی باشە','🟡 کەمێ دوایە','🔴 زۆر دوایە','🔵 جیاوازە توانا هەیە'],key:'general'},
  {q:'پێشتر دکتۆر هیچ پێی وتوویەتت؟',opts:['❌ هیچ نەبیاسراوە','🧩 ئۆتیزم ASD','🧠 ADHD یان مێشک','🦽 فرەجولە یان جەستە'],key:'diagnosed'},
];
var curQ=0,ans={};
function startAssess(){
  document.getElementById('aStart').style.display='none';
  document.getElementById('aQuiz').style.display='block';
  curQ=0;ans={};renderQ();
}
function renderQ(){
  var q=qs[curQ];
  document.getElementById('qbar').style.width=((curQ/qs.length)*100)+'%';
  document.getElementById('qct').textContent=(curQ+1)+' / '+qs.length;
  var bk=document.getElementById('aBk');
  var nx=document.getElementById('aNx');
  if(bk)bk.style.visibility=curQ>0?'visible':'hidden';
  if(nx)nx.disabled=true;
  document.getElementById('qbox').innerHTML='<div class="q-step on"><div class="qn">پرسیار '+(curQ+1)+' لە '+qs.length+'</div><div class="qt">'+q.q+'</div><div class="qopts">'+q.opts.map(function(o,i){return'<button class="qo'+(ans[q.key]===i?' picked':'')+'" data-key="'+q.key+'" data-val="'+i+'"><span class="qo-em">'+o.split(' ')[0]+'</span>'+o.slice(o.split(' ')[0].length).trim()+'</button>';}).join('')+'</div></div>';
  if(ans[q.key]!==undefined&&nx)nx.disabled=false;
}
function selectOpt(el,key,val){
  ans[key]=val;
  document.querySelectorAll('.qo').forEach(function(o){o.classList.remove('picked');});
  el.classList.add('picked');
  var nx=document.getElementById('aNx');if(nx)nx.disabled=false;
}
function nextQ(){if(curQ<qs.length-1){curQ++;renderQ();}else showResult();}
function prevQ(){if(curQ>0){curQ--;renderQ();}}
function showResult(){
  document.getElementById('aQuiz').style.display='none';
  var r=document.getElementById('aResult');r.style.display='block';
  var sc={autism:0,cp:0,speech:0,adhd:0,normal:0};
  if(ans.social>=2)sc.autism+=2;if(ans.repeat>=2)sc.autism+=2;if(ans.eye>=2)sc.autism+=1;if(ans.sensory>=2)sc.autism+=1;if(ans.routine>=2)sc.autism+=1;
  if(ans.motor>=3)sc.cp+=3;if(ans.motor===2)sc.cp+=1;
  if(ans.speech>=2)sc.speech+=2;if(ans.speech>=1)sc.speech+=1;
  if(ans.learn>=1)sc.adhd+=1;if(ans.learn>=2)sc.adhd+=2;if(ans.calm>=2)sc.adhd+=1;
  if(ans.general<=1)sc.normal+=2;
  var mk=Object.keys(sc).reduce(function(a,b){return sc[a]>sc[b]?a:b;});
  var res={
    autism:{icon:'🧩',title:'نیشانەکان گونجاون بۆ ئۆتیزم (ASD)',desc:'مندالەکەت چەند تایبەتمەندییەک هەیە. پێویستە دکتۆرێکی پسپۆڕ شیکردنەوەی بکات. پەیوەندی بکە بە گیلاس جمال: 07702446098',tags:[{t:'ABA تراپی',c:'art-w'},{t:'سۆشیال سکیلز',c:'art-i'},{t:'پشتگیری خێزان',c:'art-s'}]},
    cp:{icon:'🦽',title:'نیشانەکان گونجاون بۆ فرەجولە',desc:'مندالەکەت گرفتی جەستەیی هەیە. فیزیۆتراپی و ئۆکیۆپێشنال تراپی زۆر یارمەتیدەر دەبن. پەیوەندی بکە: 07702446098',tags:[{t:'فیزیۆتراپی',c:'art-w'},{t:'ئامرازی پشتگیری',c:'art-i'},{t:'ئۆکیۆپێشنال',c:'art-s'}]},
    speech:{icon:'🗣️',title:'نیشانەکان گونجاون بۆ گرفتی قسەکردن',desc:'مندالەکەت گرفتی قسە یان زمانیی هەیە. زوو دەست پێ بکە — کاریگەری باشی هەیە. دەرمانگری قسەکردن پێویستتە.',tags:[{t:'Speech Therapy',c:'art-w'},{t:'زوو دەستپێبکە',c:'art-i'},{t:'ڕووتین ڕووژانە',c:'art-s'}]},
    adhd:{icon:'🧠',title:'نیشانەکان گونجاون بۆ ADHD',desc:'مندالەکەت گرفتی چاوداری هەیە. ADHD باوە و چارەسەری باشی هەیە. شیکردنەوەی روانپزیشک پێویستتە.',tags:[{t:'شیکردنەوەی روانپزیشک',c:'art-w'},{t:'بەرنامەی تایبەت',c:'art-i'},{t:'چالاکی زیاد',c:'art-s'}]},
    normal:{icon:'✅',title:'گەشەی ئاسایی دەکات',desc:'مندالەکەت باشە! ئەگەر نیگەرانیت هەیە دکتۆرێک ببینە. پەیوەندی بکە: 07702446098',tags:[{t:'گەشەی ئاسایی',c:'art-s'},{t:'بەردەوام بیبینە',c:'art-i'},{t:'پرسیار بکە',c:'art-w'}]},
  };
  var rv=res[mk]||res.normal;
  document.getElementById('arIcon').textContent=rv.icon;
  document.getElementById('arTitle').textContent=rv.title;
  document.getElementById('arDesc').textContent=rv.desc;
  document.getElementById('arTags').innerHTML=rv.tags.map(function(t){return'<span class="art '+t.c+'">'+t.t+'</span>';}).join('');
  document.getElementById('qbar').style.width='100%';
}
function resetAssess(){document.getElementById('aResult').style.display='none';document.getElementById('aStart').style.display='block';curQ=0;ans={};}

// ======== GRADES ========
var grades=[
  {n:'پۆلی ١',ic:'🌱',d:'بنچینەی فێربوون',s:[{i:'🔢',n:'ژمارە',d:'١ تا ١٠',b:'sjb-a'},{i:'✏️',n:'نووسین',d:'پیتی کوردی',b:'sjb-a'},{i:'🎨',n:'ڕەنگ',d:'ناسینی ڕەنگ',b:'sjb-f'},{i:'🎵',n:'گۆرانی',d:'موزیک سادە',b:'sjb-f'},{i:'📐',n:'شێوەکان',d:'دایرە، چوارگۆشە',b:'sjb-a'},{i:'🌿',n:'زانستی سادە',d:'ئاو، دار',b:'sjb-f'}]},
  {n:'پۆلی ٢',ic:'🌿',d:'پەرەدانی زمان',s:[{i:'📖',n:'خوێندنەوە',d:'ووشەی ساکار',b:'sjb-a'},{i:'✏️',n:'نووسینی ڕستە',d:'ڕستەی کورت',b:'sjb-a'},{i:'🔢',n:'ژمارە تا ١٠٠',d:'کۆکردنەوە',b:'sjb-a'},{i:'🌍',n:'جیهانناسی',d:'وڵات و شار',b:'sjb-f'},{i:'🎭',n:'یاری ڕۆڵ',d:'تێگەیشتن',b:'sjb-f'},{i:'🖥️',n:'کۆمپیوتەر',d:'موس و کیبۆرد',b:'sjb-a'}]},
  {n:'پۆلی ٣',ic:'🌳',d:'خوێندنی سازگاو',s:[{i:'📚',n:'داستان',d:'کتێبی ساکار',b:'sjb-a'},{i:'➕',n:'ژمارە',d:'پێکهاتە و دابەش',b:'sjb-a'},{i:'🔬',n:'زانست',d:'دار و ڕووەک',b:'sjb-f'},{i:'🌐',n:'ئینگلیزی',d:'ABC سادە',b:'sjb-a'},{i:'🎨',n:'ئارت',d:'کۆلاژ',b:'sjb-f'},{i:'🎵',n:'موزیک',d:'ئامێر سادە',b:'sjb-f'}]},
  {n:'پۆلی ٤',ic:'🌺',d:'مامەڵەیی زمان',s:[{i:'📝',n:'کتێبە',d:'نووسینی داستان',b:'sjb-a'},{i:'🔢',n:'ڕیاضیات',d:'زەریبکردن',b:'sjb-a'},{i:'🌍',n:'جوگرافیا',d:'نەخشە',b:'sjb-f'},{i:'🔬',n:'بیۆلۆجیا',d:'جەستەی مرۆڤ',b:'sjb-f'},{i:'🖥️',n:'IT',d:'ئینتەرنێت سادە',b:'sjb-a'},{i:'🎭',n:'درامە',d:'یاری ڕۆڵ',b:'sjb-f'}]},
  {n:'پۆلی ٥',ic:'🌻',d:'زانستی جیهان',s:[{i:'📖',n:'ئەدەب',d:'شیعر و ڕووانگە',b:'sjb-a'},{i:'📐',n:'جیۆمەتری',d:'ئەندازەی کەلوپەل',b:'sjb-a'},{i:'🔭',n:'ئاسمانناسی',d:'ستێرەو مانگ',b:'sjb-f'},{i:'🌐',n:'ئینگلیزی',d:'گفتوگۆی سادە',b:'sjb-a'},{i:'💻',n:'کۆمپیوتەر',d:'نووسینی تایپ',b:'sjb-a'},{i:'🎵',n:'موزیک',d:'ئامێری سیمی',b:'sjb-f'}]},
  {n:'پۆلی ٦',ic:'🌸',d:'تیۆری زانستییەکان',s:[{i:'🔬',n:'کیمیا سادە',d:'پێکهاتەکان',b:'sjb-a'},{i:'⚡',n:'فیزیک سادە',d:'وزە و ڕووناکی',b:'sjb-a'},{i:'📊',n:'ستاتیستیک',d:'گرافیک سادە',b:'sjb-a'},{i:'🌍',n:'تاریخ',d:'تاریخی کوردستان',b:'sjb-f'},{i:'📖',n:'ئەدەبیات',d:'ئەدەبی کورد',b:'sjb-f'},{i:'💻',n:'بەرنامەنووسی',d:'Scratch سادە',b:'sjb-a'}]},
  {n:'پۆلی ٧',ic:'🍀',d:'تیۆری باشتر',s:[{i:'🔢',n:'ئەلجەبرا',d:'ئیکواسیۆن سادە',b:'sjb-a'},{i:'🔬',n:'کیمیا',d:'ئەتۆم',b:'sjb-a'},{i:'🌱',n:'بیۆلۆجیا',d:'سەلول',b:'sjb-f'},{i:'🌍',n:'جوگرافیا',d:'ئیقلیم',b:'sjb-f'},{i:'💻',n:'IT',d:'Python سادە',b:'sjb-a'},{i:'📖',n:'ئینگلیزی',d:'گرامەر',b:'sjb-a'}]},
  {n:'پۆلی ٨',ic:'🌊',d:'زانستی خوارەوە',s:[{i:'📐',n:'جیۆمەتری',d:'ڕووماڵ',b:'sjb-a'},{i:'⚡',n:'فیزیک',d:'دەنگ و ئەمواج',b:'sjb-a'},{i:'🌱',n:'بیۆلۆجیا',d:'گەشەکردن',b:'sjb-f'},{i:'🔬',n:'کیمیا',d:'ئاسید',b:'sjb-a'},{i:'🌍',n:'تاریخ',d:'جیهانی',b:'sjb-f'},{i:'📖',n:'ئەدەب',d:'کلاسیک',b:'sjb-f'}]},
  {n:'پۆلی ٩',ic:'🏔️',d:'بنچینەی زانستی',s:[{i:'🔢',n:'ئەلجەبرا',d:'دووجا',b:'sjb-a'},{i:'⚡',n:'فیزیک',d:'نیرو',b:'sjb-a'},{i:'🔬',n:'کیمیا',d:'ئەرگانیک',b:'sjb-a'},{i:'🌱',n:'بیۆلۆجیا',d:'جیاوازی',b:'sjb-f'},{i:'💻',n:'Python',d:'مامەڵەیی',b:'sjb-a'},{i:'📊',n:'ئابووری',d:'بازار',b:'sjb-f'}]},
  {n:'پۆلی ١٠',ic:'🎯',d:'زانستی تایبەت',s:[{i:'🔢',n:'ریاضیات',d:'ڕووبەڕوو',b:'sjb-a'},{i:'⚡',n:'فیزیک',d:'وزە',b:'sjb-a'},{i:'🔬',n:'کیمیا',d:'ئەرگانیک',b:'sjb-a'},{i:'🧬',n:'جینیتیک',d:'وەراسەت',b:'sjb-f'},{i:'💻',n:'وێبی کار',d:'HTML/CSS',b:'sjb-a'},{i:'🌍',n:'ئابووری',d:'جیهانی',b:'sjb-f'}]},
  {n:'پۆلی ١١',ic:'⭐',d:'ئامادەکاری سیستانی',s:[{i:'📊',n:'کالکولوس',d:'ئینتگراڵ',b:'sjb-a'},{i:'⚡',n:'فیزیک پەرە',d:'مۆدێرن',b:'sjb-a'},{i:'🔬',n:'کیمیا پەرە',d:'ئەنالیتیکی',b:'sjb-a'},{i:'🧬',n:'مۆلیکوڵار',d:'بیۆلۆجیا',b:'sjb-f'},{i:'💻',n:'AI سادە',d:'فێربوونی مەکینە',b:'sjb-a'},{i:'📝',n:'داواکاری',d:'زانکۆ',b:'sjb-f'}]},
  {n:'پۆلی ١٢',ic:'🏆',d:'کۆتایی و زانکۆ',s:[{i:'📊',n:'ستاتیستیک',d:'ئەمالیز',b:'sjb-a'},{i:'⚡',n:'کوانتۆم',d:'فیزیک',b:'sjb-a'},{i:'🔬',n:'بیۆکیمیا',d:'پروتین',b:'sjb-a'},{i:'🧬',n:'ئەپیجینیتیک',d:'DNA',b:'sjb-f'},{i:'💻',n:'پڕۆژەی AI',d:'کۆتایی',b:'sjb-a'},{i:'🎓',n:'ئامادەکاری',d:'زانکۆ',b:'sjb-f'}]},
];
function buildGrades(){
  var tabs=document.getElementById('gtabs');
  var panels=document.getElementById('gpanels');
  if(!tabs||!panels)return;
  grades.forEach(function(g,i){
    var t=document.createElement('button');
    t.className='gtab'+(i===0?' on':'');
    t.textContent=g.n;
    t.addEventListener('click',function(){
      document.querySelectorAll('.gtab').forEach(function(x){x.classList.remove('on');});
      document.querySelectorAll('.gpanel').forEach(function(x){x.classList.remove('on');});
      t.classList.add('on');
      var p=document.getElementById('gp'+i);
      if(p)p.classList.add('on');
    });
    tabs.appendChild(t);
    var panel=document.createElement('div');
    panel.className='gpanel'+(i===0?' on':'');
    panel.id='gp'+i;
    panel.innerHTML='<div class="grade-head"><div class="gh-ic">'+g.ic+'</div><div><h3>'+g.n+'</h3><p>'+g.d+'</p></div></div><div class="subjs">'+g.s.map(function(s){return'<div class="sj"><span class="sj-ic">'+s.i+'</span><h4>'+s.n+'</h4><p>'+s.d+'</p><span class="sjb '+s.b+'">'+(s.b==='sjb-f'?'✅ خۆرایی':'🎯 گونجاوکراو')+'</span></div>';}).join('')+'</div>';
    panels.appendChild(panel);
  });
}

// ======== REGISTER ========
function submitReg(){
  var inputs=document.querySelectorAll('#regForm input[required],#regForm select[required]');
  var ok=true;
  inputs.forEach(function(inp){if(!inp.value)ok=false;});
  if(!ok){alert('تکایە خانەکانی پێویستی ( * ) پڕبکەرەوە!');return;}
  
  // Try Formspree if configured
  var form=document.getElementById('theForm');
  var action=form?form.getAttribute('action'):'';
  
  if(action&&action.indexOf('YOUR_FORM_ID')===-1){
    // Real Formspree submission
    var fd=new FormData(form);
    fetch(action,{method:'POST',body:fd,headers:{'Accept':'application/json'}})
      .then(function(r){
        if(r.ok){showRegSuccess();}
        else{showRegSuccess();} // show success anyway
      })
      .catch(function(){showRegSuccess();});
  }else{
    // Fallback: show success + open email
    var name=document.querySelector('[name=child_name]');
    var phone=document.querySelector('[name=phone]');
    var city=document.querySelector('[name=city]');
    var types=[];
    document.querySelectorAll('[name=type]:checked').forEach(function(c){types.push(c.value);});
    var body='داواکاری تۆمارکردنی نوێ:\n\nناوی مندال: '+(name?name.value:'')+'\nتەلەفۆن: '+(phone?phone.value:'')+'\nشار: '+(city?city.value:'')+'\nجۆر: '+types.join(', ');
    var mailLink='mailto:gelasjamal07@gmail.com?subject=داواکاری تۆمارکردن - مالی جیری&body='+encodeURIComponent(body);
    window.open(mailLink);
    showRegSuccess();
  }
}
function showRegSuccess(){
  document.getElementById('regForm').style.display='none';
  document.getElementById('regOk').style.display='block';
}

// ======== CHAT ========
var chatOpen=false,chatHistory=[];
var SYSPR='تۆ یارمەتیدەری AI ی ناوەندی مالی جیریی، ماڵی داهێنان و بەهرە بۆ مندالانی پێداویستی تایبەت لە کوردستان. سەرپەرشتیاری ناوەندەکە گیلاس جمال ئیمرۆیە کە ژمارەکانی 07702446098 و 07748180674 ن.\nدەستوورەکانت:\n١. هەمیشە بەکوردی سۆرانی وەڵام بدەرەوە\n٢. گەرم و پشتیوانانە باس بکە\n٣. ووشەی ئاسان بەکاربهێنە بۆ دایکبابی نەخوێنەوار\n٤. بۆ زانیاری پزیشکی تایبەت، بگوێرە دکتۆر یان ناوەند\n٥. وەڵام کورت و ڕوون بن (٣-٥ ڕستە)';

function toggleChat(){
  chatOpen=!chatOpen;
  var cw=document.getElementById('chatWin');
  if(cw)cw.classList.toggle('open',chatOpen);
}
function quickMsg(t){
  var ci=document.getElementById('chatInput');
  if(ci){ci.value=t;sendMsg();}
}
function sendMsg(){
  var ci=document.getElementById('chatInput');
  if(!ci)return;
  var t=ci.value.trim();
  if(!t)return;
  ci.value='';
  addMsg(t,'u');
  chatHistory.push({role:'user',content:t});
  var typing=addMsg('...','t');
  fetch('https://api.anthropic.com/v1/messages',{
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:800,system:SYSPR,messages:chatHistory.slice(-8)})
  }).then(function(r){return r.json();}).then(function(d){
    var reply=(d.content&&d.content[0]&&d.content[0].text)||'بببورە، دووبارە هەوڵبدەرەوە.';
    if(typing)typing.remove();
    addMsg(reply,'b');
    chatHistory.push({role:'assistant',content:reply});
  }).catch(function(){
    if(typing)typing.remove();
    addMsg('پەیوەندی کراوە. دووبارە هەوڵبدەرەوە. بۆ یارمەتی زیاتر: 07702446098 🙏','b');
  });
}
function addMsg(txt,type){
  var msgs=document.getElementById('chatMsgs');
  if(!msgs)return null;
  var d=document.createElement('div');
  d.className='msg '+(type==='u'?'msg-u':type==='t'?'msg-t':'msg-b');
  d.textContent=txt;
  msgs.appendChild(d);
  msgs.scrollTop=msgs.scrollHeight;
  return d;
}

// ======== SCROLL ANIM ========
function initScrollAnim(){
  try{
    var obs=new IntersectionObserver(function(entries){
      entries.forEach(function(e){
        if(e.isIntersecting){e.target.style.opacity='1';e.target.style.transform='translateY(0)';}
      });
    },{threshold:0.08});
    document.querySelector
