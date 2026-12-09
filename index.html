import os
import json
import threading
import logging
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes
from telegram.error import BadRequest

# ================== CẤU HÌNH HỆ THỐNG (TẤT CẢ TRONG 1 FILE) ==================
BOT_TOKEN = "9294243895:AAHgWU84pZ_twu7RLLFjPJDE57l4qs85z5M"
ADMIN_ID = 7577500803
BOT_USERNAME = "Xacminh_nhanthuong_bot"

# Cổng chạy Web App cục bộ trên điện thoại (Pydroid 3 / Termux)
LOCAL_PORT = 8080

# Dán link HTTPS công khai (GitHub Pages / Cloudflare Pages / ngrok) vào đây để nút Telegram mở thẳng giao diện:
PUBLIC_WEB_URL = ""

REQUIRED_CHANNELS = [
    {"name": "📢 Kênh bắt buộc tham gia 1", "chat_id": "@channelgood88", "url": "https://t.me/channelgood88"},
    {"name": "🔥 Kênh bắt buộc tham gia 2", "chat_id": "@h19vippro", "url": "https://t.me/h19vippro"},
    {"name": "🎁 Kênh bắt buộc tham gia 3", "chat_id": "@topbaokhuyenmai", "url": "https://t.me/topbaokhuyenmai"},
    {"name": "💬 Nhóm bắt buộc tham gia", "chat_id": "@noichuyendaoly", "url": "https://t.me/noichuyendaoly"},
]

DB_FILE = "users_data.json"
logging.basicConfig(format="%(asctime)s - %(levelname)s - %(message)s", level=logging.INFO)

HTML_CONTENT = r"""<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Arcade Xu Ảo - Vòng Quay & Xúc Xắc 35s</title>
<style>
  :root {
    --bg: #0b0f19;
    --card: #151c2c;
    --card-2: #1e293b;
    --accent: #f59e0b;
    --accent-2: #3b82f6;
    --green: #10b981;
    --red: #ef4444;
    --text: #f8fafc;
    --muted: #94a3b8;
    --border: #283548;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
  body { background: var(--bg); color: var(--text); padding-bottom: 76px; }
  .header {
    background: linear-gradient(135deg, #162035, #0f172a);
    padding: 14px 16px;
    border-bottom: 1px solid var(--border);
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky; top: 0; z-index: 50;
  }
  .brand { font-weight: 800; font-size: 16px; color: var(--accent); letter-spacing: 0.5px; }
  .badge-timer {
    background: rgba(245, 158, 11, 0.15);
    border: 1px solid var(--accent);
    color: var(--accent);
    padding: 5px 10px;
    border-radius: 20px;
    font-weight: 700;
    font-size: 13px;
  }
  .container { max-width: 520px; margin: 0 auto; padding: 14px; }
  .wallet-card {
    background: linear-gradient(135deg, #1e293b, #0f172a);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 16px;
    margin-bottom: 14px;
  }
  .wallet-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .xu-label { font-size: 12px; color: var(--muted); }
  .xu-val { font-size: 26px; font-weight: 800; color: var(--accent); margin-top: 2px; }
  .spin-pill {
    background: rgba(16, 185, 129, 0.15);
    border: 1px solid var(--green);
    color: var(--green);
    padding: 6px 12px;
    border-radius: 12px;
    font-size: 13px;
    font-weight: 700;
  }
  .wallet-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .btn {
    border: none; border-radius: 10px; padding: 11px 14px; font-weight: 700; font-size: 14px;
    cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px;
    transition: transform 0.1s ease, opacity 0.2s;
  }
  .btn:active { transform: scale(0.97); }
  .btn-gold { background: linear-gradient(135deg, #f59e0b, #d97706); color: #111827; }
  .btn-blue { background: linear-gradient(135deg, #3b82f6, #2563eb); color: #fff; }
  .btn-green { background: linear-gradient(135deg, #10b981, #059669); color: #fff; }
  .btn-dark { background: var(--card-2); color: var(--text); border: 1px solid var(--border); }

  .card {
    background: var(--card); border: 1px solid var(--border); border-radius: 16px;
    padding: 16px; margin-bottom: 14px;
  }
  .card-title { font-size: 15px; font-weight: 700; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; }

  .wheel-wrap { position: relative; width: 250px; height: 250px; margin: 12px auto; }
  .wheel-pointer {
    position: absolute; top: -10px; left: 50%; transform: translateX(-50%);
    width: 0; height: 0; border-left: 12px solid transparent; border-right: 12px solid transparent;
    border-top: 22px solid #ef4444; z-index: 10;
  }
  canvas#wheelCanvas { width: 250px; height: 250px; border-radius: 50%; border: 4px solid var(--accent); transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99); }

  .dice-box {
    display: flex; justify-content: center; gap: 14px; margin: 14px 0;
    background: #0b0f19; padding: 14px; border-radius: 12px; border: 1px solid var(--border);
  }
  .die {
    width: 54px; height: 54px; background: #fff; color: #111; border-radius: 12px;
    display: flex; align-items: center; justify-content: center; font-size: 26px; font-weight: 900;
    box-shadow: 0 4px 12px rgba(0,0,0,0.4);
  }
  .bet-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 10px; }
  .bet-option {
    background: var(--card-2); border: 2px solid var(--border); border-radius: 12px;
    padding: 12px; text-align: center; cursor: pointer;
  }
  .bet-option.active { border-color: var(--accent); background: rgba(245, 158, 11, 0.12); }
  .chip-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin: 10px 0; }
  .chip {
    background: var(--card-2); border: 1px solid var(--border); color: var(--text);
    padding: 7px 4px; border-radius: 8px; font-size: 12px; font-weight: 700; cursor: pointer; text-align: center;
  }
  .chip.active { background: var(--accent); color: #111; border-color: var(--accent); }

  .tab-strip { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 6px; margin-bottom: 10px; }
  .tab-pill {
    background: var(--card-2); border: 1px solid var(--border); color: var(--muted);
    padding: 7px 14px; border-radius: 20px; font-size: 13px; font-weight: 600; white-space: nowrap; cursor: pointer;
  }
  .tab-pill.active { background: var(--accent); color: #111; border-color: var(--accent); }
  .btn-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .custom-link-btn {
    background: var(--card-2); border: 1px solid var(--border); border-radius: 12px;
    padding: 12px; color: var(--text); text-decoration: none; font-size: 13px; font-weight: 600;
    display: flex; align-items: center; gap: 8px;
  }

  .ref-box {
    background: #0b0f19; border: 1px dashed var(--accent); border-radius: 10px;
    padding: 10px; font-size: 12px; word-break: break-all; color: var(--accent); margin: 8px 0;
  }
  .nav-bottom {
    position: fixed; bottom: 0; left: 0; right: 0; background: #111827;
    border-top: 1px solid var(--border); display: grid; grid-template-columns: repeat(3, 1fr);
    padding: 8px 0; z-index: 60;
  }
  .nav-item {
    background: none; border: none; color: var(--muted); font-size: 12px; font-weight: 600;
    display: flex; flex-direction: column; align-items: center; gap: 3px; cursor: pointer;
  }
  .nav-item.active { color: var(--accent); }
  .page { display: none; }
  .page.active { display: block; }
  .modal-backdrop {
    position: fixed; inset: 0; background: rgba(0,0,0,0.75); display: none;
    align-items: center; justify-content: center; padding: 16px; z-index: 100;
  }
  .modal-backdrop.open { display: flex; }
  .modal {
    background: var(--card); border: 1px solid var(--border); border-radius: 16px;
    padding: 18px; width: 100%; max-width: 400px;
  }
  input, select {
    width: 100%; background: #0b0f19; border: 1px solid var(--border); color: var(--text);
    padding: 10px 12px; border-radius: 8px; margin: 6px 0 12px; font-size: 14px;
  }
  .notice { font-size: 11px; color: var(--muted); text-align: center; margin-top: 6px; }
</style>
</head>
<body>

<div class="header">
  <div class="brand">🎮 ARCADE XU ẢO</div>
  <div class="badge-timer">⏱ Xúc xắc: <span id="timerText">35s</span></div>
</div>

<div class="container">
  <div class="wallet-card">
    <div class="wallet-top">
      <div>
        <div class="xu-label">Số dư Xu Giải Trí (Không quy đổi tiền thật)</div>
        <div class="xu-val"><span id="xuBalance">10,000</span> Xu</div>
      </div>
      <div class="spin-pill">🎡 <span id="spinCount">1</span> lượt quay</div>
    </div>
    <div class="wallet-actions">
      <button class="btn btn-green" onclick="openModal('depositModal')">➕ Nạp Xu Ảo</button>
      <button class="btn btn-blue" onclick="openModal('withdrawModal')">🎁 Đổi Quà Xu Ảo</button>
    </div>
  </div>

  <!-- TRANG 1 -->
  <div id="page-games" class="page active">
    <div class="card">
      <div class="card-title">
        <span>🎡 Vòng Quay May Mắn (0 - 100.000 Xu)</span>
        <span style="font-size:12px;color:var(--green)">Ngẫu nhiên minh bạch</span>
      </div>
      <div class="wheel-wrap">
        <div class="wheel-pointer"></div>
        <canvas id="wheelCanvas" width="250" height="250"></canvas>
      </div>
      <button class="btn btn-gold" style="width:100%" id="spinBtn" onclick="spinWheel()">
        🎯 QUAY NGAY (Tốn 1 lượt quay)
      </button>
      <div id="spinResult" class="notice" style="font-size:13px;color:var(--accent);margin-top:8px;"></div>
    </div>

    <div class="card">
      <div class="card-title">
        <span>🎲 Xúc Xắc Tự Động (Chu kỳ 35 giây)</span>
        <span style="font-size:12px;color:var(--muted)">Phiên #<span id="roundId">101</span></span>
      </div>
      <div class="dice-box">
        <div class="die" id="die1">🎲</div>
        <div class="die" id="die2">🎲</div>
        <div class="die" id="die3">🎲</div>
      </div>
      <div id="diceOutcome" style="text-align:center;font-weight:700;font-size:14px;color:var(--accent);">
        Đang nhận chọn cửa giải trí...
      </div>

      <div class="bet-grid">
        <div class="bet-option" id="opt-tai" onclick="selectSide('TÀI')">
          <div style="font-size:16px;font-weight:800;color:var(--accent)">TÀI (11 - 17)</div>
          <div style="font-size:11px;color:var(--muted)">Thưởng x1.95 Xu</div>
        </div>
        <div class="bet-option" id="opt-xiu" onclick="selectSide('XỈU')">
          <div style="font-size:16px;font-weight:800;color:var(--accent-2)">XỈU (4 - 10)</div>
          <div style="font-size:11px;color:var(--muted)">Thưởng x1.95 Xu</div>
        </div>
      </div>

      <div class="chip-row">
        <div class="chip active" onclick="selectChip(1000, this)">1,000</div>
        <div class="chip" onclick="selectChip(5000, this)">5,000</div>
        <div class="chip" onclick="selectChip(10000, this)">10,000</div>
        <div class="chip" onclick="selectChip(50000, this)">50,000</div>
      </div>

      <button class="btn btn-gold" style="width:100%" onclick="placeBet()">
        ✅ Đặt Xu Giải Trí (<span id="selectedBetLabel">Chưa chọn cửa</span>)
      </button>
      <div id="activeBetInfo" class="notice" style="color:var(--green);margin-top:8px;"></div>
    </div>
  </div>

  <!-- TRANG 2 -->
  <div id="page-links" class="page">
    <div class="card">
      <div class="card-title">
        <span>📂 Danh Mục & Nút Liên Kết</span>
        <button class="btn btn-dark" style="padding:5px 10px;font-size:12px;" onclick="openModal('manageModal')">⚙️ Thêm Ngăn/Nút</button>
      </div>
      <div class="tab-strip" id="sectionTabs"></div>
      <div class="btn-grid" id="sectionButtons"></div>
    </div>
  </div>

  <!-- TRANG 3 -->
  <div id="page-invite" class="page">
    <div class="card">
      <div class="card-title">
        <span>🤝 Mời Bạn Bè Nhận Lượt Quay</span>
        <span style="font-size:12px;color:var(--green)">+1 lượt / 1 bạn hợp lệ</span>
      </div>
      <p style="font-size:13px;color:var(--muted);line-height:1.5;">
        Chia sẻ link bên dưới. Khi bạn bè bấm vào link và tham gia đủ <b>4 kênh/nhóm bắt buộc</b> trên Bot <b>@Xacminh_nhanthuong_bot</b>, bạn sẽ nhận ngay <b>+1 Lượt Quay May Mắn</b>!
      </p>
      <div class="ref-box" id="refLinkBox">https://t.me/Xacminh_nhanthuong_bot?start=7577500803</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
        <button class="btn btn-gold" onclick="copyRefLink()">📋 Sao chép Link</button>
        <a class="btn btn-blue" href="https://t.me/Xacminh_nhanthuong_bot" target="_blank" style="text-decoration:none;">🤖 Mở Bot Xác Minh</a>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span>📢 4 Kênh & Nhóm Bắt Buộc Tham Gia</span></div>
      <div style="display:flex;flex-direction:column;gap:8px;">
        <a class="custom-link-btn" href="https://t.me/channelgood88" target="_blank">📢 Kênh bắt buộc tham gia 1 (@channelgood88)</a>
        <a class="custom-link-btn" href="https://t.me/h19vippro" target="_blank">🔥 Kênh bắt buộc tham gia 2 (@h19vippro)</a>
        <a class="custom-link-btn" href="https://t.me/topbaokhuyenmai" target="_blank">🎁 Kênh bắt buộc tham gia 3 (@topbaokhuyenmai)</a>
        <a class="custom-link-btn" href="https://t.me/noichuyendaoly" target="_blank">💬 Nhóm bắt buộc tham gia (@noichuyendaoly)</a>
      </div>
      <button class="btn btn-green" style="width:100%;margin-top:12px;" onclick="simulateVerify()">
        ✅ Giả lập Xác Minh Thành Công (+1 Lượt Quay)
      </button>
    </div>
  </div>
</div>

<div class="nav-bottom">
  <button class="nav-item active" onclick="switchPage('games', this)"><span>🎮</span><span>Trò Chơi 35s</span></button>
  <button class="nav-item" onclick="switchPage('links', this)"><span>📂</span><span>Ngăn & Nút</span></button>
  <button class="nav-item" onclick="switchPage('invite', this)"><span>🤝</span><span>Mời Bạn Bè</span></button>
</div>

<div class="modal-backdrop" id="depositModal">
  <div class="modal">
    <h3 style="margin-bottom:10px;">➕ Nạp Xu Giải Trí Ảo</h3>
    <select id="depositAmount">
      <option value="10000">10,000 Xu Ảo</option>
      <option value="50000">50,000 Xu Ảo</option>
      <option value="100000">100,000 Xu Ảo</option>
    </select>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
      <button class="btn btn-dark" onclick="closeModal('depositModal')">Đóng</button>
      <button class="btn btn-green" onclick="confirmDeposit()">Nhận Xu Ngay</button>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="withdrawModal">
  <div class="modal">
    <h3 style="margin-bottom:10px;">🎁 Đổi Quà / Rút Xu Ảo</h3>
    <p style="font-size:12px;color:var(--muted);margin-bottom:8px;">Lưu ý: Đây là hệ thống điểm giải trí ảo, không quy đổi tiền mặt.</p>
    <input type="number" id="withdrawAmount" placeholder="Nhập số Xu muốn đổi (VD: 5000)">
    <input type="text" id="withdrawNote" placeholder="Nhập vật phẩm ảo / ID nhận quà">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
      <button class="btn btn-dark" onclick="closeModal('withdrawModal')">Đóng</button>
      <button class="btn btn-blue" onclick="confirmWithdraw()">Xác Nhận Đổi</button>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="manageModal">
  <div class="modal">
    <h3 style="margin-bottom:10px;">⚙️ Thêm Ngăn / Nút Liên Kết</h3>
    <input type="text" id="newSectionName" placeholder="Tên ngăn mới (để trống nếu thêm vào ngăn hiện tại)">
    <input type="text" id="newBtnName" placeholder="Tên nút hiển thị (VD: 🎁 Nhận Code)">
    <input type="text" id="newBtnUrl" placeholder="Đường dẫn URL (https://t.me/...)">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
      <button class="btn btn-dark" onclick="closeModal('manageModal')">Đóng</button>
      <button class="btn btn-gold" onclick="addCustomItem()">Lưu Lại</button>
    </div>
  </div>
</div>

<script>
  const params = new URLSearchParams(window.location.search);
  const uid = params.get("uid") || "7577500803";
  const initSpins = parseInt(params.get("spins") || "1", 10);

  const state = {
    xu: 10000,
    spins: isNaN(initSpins) ? 1 : initSpins,
    timer: 35,
    round: 101,
    selectedSide: null,
    selectedChip: 1000,
    currentBet: null,
    activeSectionIdx: 0,
    sections: [
      {
        name: "📢 Kênh Chính Thức",
        buttons: [
          { label: "📢 Kênh bắt buộc 1", url: "https://t.me/channelgood88" },
          { label: "🔥 Kênh bắt buộc 2", url: "https://t.me/h19vippro" },
          { label: "🎁 Kênh bắt buộc 3", url: "https://t.me/topbaokhuyenmai" },
          { label: "💬 Nhóm cộng đồng", url: "https://t.me/noichuyendaoly" }
        ]
      },
      {
        name: "🤖 Hỗ Trợ & Bot",
        buttons: [
          { label: "✅ Bot Xác Minh", url: "https://t.me/Xacminh_nhanthuong_bot" }
        ]
      }
    ]
  };

  document.getElementById("refLinkBox").innerText = `https://t.me/Xacminh_nhanthuong_bot?start=${uid}`;

  function updateUI() {
    document.getElementById("xuBalance").innerText = state.xu.toLocaleString("vi-VN");
    document.getElementById("spinCount").innerText = state.spins;
    document.getElementById("roundId").innerText = state.round;
    renderSections();
  }

  const prizes = [
    { label: "0 Xu", val: 0, color: "#334155" },
    { label: "5,000 Xu", val: 5000, color: "#2563eb" },
    { label: "10,000 Xu", val: 10000, color: "#059669" },
    { label: "20,000 Xu", val: 20000, color: "#d97706" },
    { label: "50,000 Xu", val: 50000, color: "#7c3aed" },
    { label: "100,000 Xu", val: 100000, color: "#dc2626" }
  ];
  let currentRotation = 0;
  let isSpinning = false;

  function drawWheel() {
    const canvas = document.getElementById("wheelCanvas");
    const ctx = canvas.getContext("2d");
    const arc = (2 * Math.PI) / prizes.length;
    for (let i = 0; i < prizes.length; i++) {
      const angle = i * arc;
      ctx.beginPath();
      ctx.fillStyle = prizes[i].color;
      ctx.moveTo(125, 125);
      ctx.arc(125, 125, 122, angle, angle + arc);
      ctx.fill();
      ctx.save();
      ctx.translate(125, 125);
      ctx.rotate(angle + arc / 2);
      ctx.fillStyle = "#fff";
      ctx.font = "bold 12px sans-serif";
      ctx.textAlign = "right";
      ctx.fillText(prizes[i].label, 110, 4);
      ctx.restore();
    }
  }
  drawWheel();

  function spinWheel() {
    if (isSpinning) return;
    if (state.spins <= 0) {
      alert("Bạn đã hết lượt quay! Hãy mời thêm bạn bè xác minh qua Bot Telegram để nhận +1 lượt quay.");
      return;
    }
    isSpinning = true;
    state.spins -= 1;
    updateUI();

    const winIndex = Math.floor(Math.random() * prizes.length);
    const sliceDeg = 360 / prizes.length;
    const targetDeg = 360 * 5 + (270 - (winIndex * sliceDeg + sliceDeg / 2));
    currentRotation += targetDeg;
    document.getElementById("wheelCanvas").style.transform = `rotate(${currentRotation}deg)`;

    setTimeout(() => {
      isSpinning = false;
      const prize = prizes[winIndex];
      state.xu += prize.val;
      updateUI();
      document.getElementById("spinResult").innerText = `🎉 Kết quả: Bạn trúng ${prize.label}!`;
    }, 4100);
  }

  function selectSide(side) {
    state.selectedSide = side;
    document.getElementById("opt-tai").classList.toggle("active", side === "TÀI");
    document.getElementById("opt-xiu").classList.toggle("active", side === "XỈU");
    updateBetLabel();
  }

  function selectChip(val, el) {
    state.selectedChip = val;
    document.querySelectorAll(".chip").forEach(c => c.classList.remove("active"));
    el.classList.add("active");
    updateBetLabel();
  }

  function updateBetLabel() {
    document.getElementById("selectedBetLabel").innerText = state.selectedSide
      ? `${state.selectedSide} - ${state.selectedChip.toLocaleString("vi-VN")} Xu`
      : "Chưa chọn cửa";
  }

  function placeBet() {
    if (!state.selectedSide) return alert("Vui lòng chọn cửa TÀI hoặc XỈU!");
    if (state.currentBet) return alert("Bạn đã đặt cho phiên này rồi, vui lòng chờ mở bát!");
    if (state.xu < state.selectedChip) return alert("Số dư Xu không đủ!");
    state.xu -= state.selectedChip;
    state.currentBet = { side: state.selectedSide, amount: state.selectedChip };
    document.getElementById("activeBetInfo").innerText = `✅ Đã đặt ${state.selectedChip.toLocaleString("vi-VN")} Xu vào cửa ${state.selectedSide}`;
    updateUI();
  }

  function runDiceRound() {
    const d1 = Math.floor(Math.random() * 6) + 1;
    const d2 = Math.floor(Math.random() * 6) + 1;
    const d3 = Math.floor(Math.random() * 6) + 1;
    const total = d1 + d2 + d3;
    const resultSide = total >= 11 ? "TÀI" : "XỈU";

    document.getElementById("die1").innerText = d1;
    document.getElementById("die2").innerText = d2;
    document.getElementById("die3").innerText = d3;
    document.getElementById("diceOutcome").innerText = `🎲 Kết quả: ${d1} + ${d2} + ${d3} = ${total} điểm (${resultSide})`;

    if (state.currentBet) {
      if (state.currentBet.side === resultSide) {
        const winXu = Math.floor(state.currentBet.amount * 1.95);
        state.xu += winXu;
        document.getElementById("activeBetInfo").innerText = `🎉 Chúc mừng! Bạn thắng +${winXu.toLocaleString("vi-VN")} Xu!`;
      } else {
        document.getElementById("activeBetInfo").innerText = `💫 Phiên này chưa trúng (${resultSide}), thử lại phiên sau nhé!`;
      }
      state.currentBet = null;
    }
    state.round += 1;
    updateUI();
  }

  setInterval(() => {
    state.timer -= 1;
    if (state.timer <= 0) {
      runDiceRound();
      state.timer = 35;
    }
    document.getElementById("timerText").innerText = `${state.timer}s`;
  }, 1000);

  function renderSections() {
    const tabsEl = document.getElementById("sectionTabs");
    const btnsEl = document.getElementById("sectionButtons");
    tabsEl.innerHTML = "";
    state.sections.forEach((sec, idx) => {
      const btn = document.createElement("button");
      btn.className = "tab-pill" + (idx === state.activeSectionIdx ? " active" : "");
      btn.innerText = sec.name;
      btn.onclick = () => { state.activeSectionIdx = idx; renderSections(); };
      tabsEl.appendChild(btn);
    });
    btnsEl.innerHTML = "";
    const activeSec = state.sections[state.activeSectionIdx];
    if (activeSec) {
      activeSec.buttons.forEach(b => {
        const a = document.createElement("a");
        a.className = "custom-link-btn";
        a.href = b.url;
        a.target = "_blank";
        a.innerText = b.label;
        btnsEl.appendChild(a);
      });
    }
  }

  function addCustomItem() {
    const secName = document.getElementById("newSectionName").value.trim();
    const btnName = document.getElementById("newBtnName").value.trim();
    const btnUrl = document.getElementById("newBtnUrl").value.trim() || "https://t.me/Xacminh_nhanthuong_bot";
    if (secName) {
      state.sections.push({ name: secName, buttons: [] });
      state.activeSectionIdx = state.sections.length - 1;
    }
    if (btnName) {
      state.sections[state.activeSectionIdx].buttons.push({ label: btnName, url: btnUrl });
    }
    document.getElementById("newSectionName").value = "";
    document.getElementById("newBtnName").value = "";
    document.getElementById("newBtnUrl").value = "";
    closeModal("manageModal");
    renderSections();
  }

  function switchPage(pageId, el) {
    document.querySelectorAll(".page").forEach(p => p.classList.remove("active"));
    document.getElementById("page-" + pageId).classList.add("active");
    document.querySelectorAll(".nav-item").forEach(n => n.classList.remove("active"));
    el.classList.add("active");
  }

  function openModal(id) { document.getElementById(id).classList.add("open"); }
  function closeModal(id) { document.getElementById(id).classList.remove("open"); }

  function confirmDeposit() {
    const val = parseInt(document.getElementById("depositAmount").value, 10) || 10000;
    state.xu += val;
    updateUI();
    closeModal("depositModal");
    alert(`Đã cộng +${val.toLocaleString("vi-VN")} Xu giải trí vào ví!`);
  }

  function confirmWithdraw() {
    const val = parseInt(document.getElementById("withdrawAmount").value, 10);
    if (!val || val <= 0 || val > state.xu) return alert("Số Xu đổi không hợp lệ!");
    state.xu -= val;
    updateUI();
    closeModal("withdrawModal");
    alert(`Đã gửi yêu cầu đổi ${val.toLocaleString("vi-VN")} Xu ảo thành công!`);
  }

  function copyRefLink() {
    const text = document.getElementById("refLinkBox").innerText;
    navigator.clipboard?.writeText(text);
    alert("Đã sao chép link mời bạn bè: " + text);
  }

  function simulateVerify() {
    state.spins += 1;
    updateUI();
    alert("🎉 Xác minh đủ 4 kênh thành công! Bạn được cộng +1 Lượt Quay May Mắn.");
  }

  updateUI();
</script>
</body>
</html>
"""

# ================== MÁY CHỦ WEB NỘI BỘ (CHẠY SONG SONG VỚI BOT) ==================
class WebAppHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        parsed = urlparse(self.path)
        if parsed.path in ["/", "/index.html"]:
            self.send_response(200)
            self.send_header("Content-Type", "text/html; charset=utf-8")
            self.end_headers()
            self.wfile.write(HTML_CONTENT.encode("utf-8"))
        else:
            self.send_response(404)
            self.end_headers()

    def log_message(self, format, *args):
        pass


def start_local_web_server():
    server = HTTPServer(("0.0.0.0", LOCAL_PORT), WebAppHandler)
    print(f"🌐 Web App dang mo tai: http://127.0.0.1:{LOCAL_PORT}")
    server.serve_forever()


# ================== DATABASE & LOGIC BOT TELEGRAM ==================
def load_db():
    if not os.path.exists(DB_FILE):
        return {}
    try:
        with open(DB_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    except Exception:
        return {}


def save_db(data):
    with open(DB_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)


def get_user(db, user_id, username="", full_name=""):
    uid = str(user_id)
    if uid not in db:
        db[uid] = {
            "id": user_id,
            "username": username,
            "full_name": full_name,
            "invited_by": None,
            "verified": False,
            "spins": 1,
            "referrals": []
        }
    return db[uid]


async def check_all_channels(bot, user_id):
    missing = []
    for ch in REQUIRED_CHANNELS:
        try:
            member = await bot.get_chat_member(chat_id=ch["chat_id"], user_id=user_id)
            if member.status in ["left", "kicked"]:
                missing.append(ch)
        except BadRequest:
            missing.append(ch)
        except Exception:
            missing.append(ch)
    return missing


def build_join_keyboard():
    keyboard = [[InlineKeyboardButton(text=ch["name"], url=ch["url"])] for ch in REQUIRED_CHANNELS]
    keyboard.append([InlineKeyboardButton(text="✅ Xác minh đã tham gia", callback_data="verify_join")])
    return InlineKeyboardMarkup(keyboard)


def build_verified_keyboard(user_id, spins):
    base_url = PUBLIC_WEB_URL.strip() if PUBLIC_WEB_URL.strip() else f"https://t.me/{BOT_USERNAME}?start=app_{user_id}"
    sep = "&" if "?" in base_url else "?"
    app_link = f"{base_url}{sep}uid={user_id}&spins={spins}" if PUBLIC_WEB_URL.strip() else base_url
    return InlineKeyboardMarkup([
        [InlineKeyboardButton(text="🎁 Vào lấy link và nhận thưởng", url=app_link)],
        [InlineKeyboardButton(text="🔗 Lấy link mời bạn bè ngay", callback_data="get_ref_link")],
        [InlineKeyboardButton(text="📊 Kiểm tra lượt quay & Số dư", callback_data="check_stats")]
    ])


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    if not user:
        return
    db = load_db()
    u_data = get_user(db, user.id, user.username or "", user.full_name or "")

    if context.args and len(context.args) > 0:
        arg = context.args[0].strip()
        if arg.isdigit() and int(arg) != user.id and not u_data["invited_by"] and not u_data["verified"]:
            u_data["invited_by"] = arg

    save_db(db)

    welcome_text = (
        f"👋 Xin chào <b>{user.full_name}</b>!\n\n"
        "Để mở khóa <b>Vòng Quay May Mắn</b>, <b>Xúc Xắc 35s</b> và lấy link mời bạn bè nhận lượt quay miễn phí, "
        "bạn vui lòng tham gia đầy đủ <b>4 kênh/nhóm bắt buộc</b> bên dưới rồi bấm nút <b>✅ Xác minh đã tham gia</b> nhé:"
    )
    await update.message.reply_text(welcome_text, parse_mode="HTML", reply_markup=build_join_keyboard())


async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    user = query.from_user
    await query.answer()

    db = load_db()
    u_data = get_user(db, user.id, user.username or "", user.full_name or "")

    if query.data == "verify_join":
        missing = await check_all_channels(context.bot, user.id)
        if missing:
            missing_names = "\n".join([f"• {m['name']}" for m in missing])
            await query.edit_message_text(
                f"⚠️ <b>Xác minh chưa thành công!</b>\n\nBạn vẫn chưa tham gia đủ các kênh/nhóm sau:\n{missing_names}\n\n"
                "👉 Vui lòng tham gia hết các kênh trên rồi bấm <b>✅ Xác minh đã tham gia</b> lại nhé.",
                parse_mode="HTML",
                reply_markup=build_join_keyboard()
            )
            return

        first_time_verify = not u_data["verified"]
        u_data["verified"] = True

        inviter_id = u_data.get("invited_by")
        if first_time_verify and inviter_id and inviter_id in db:
            inviter = db[inviter_id]
            if str(user.id) not in inviter["referrals"]:
                inviter["referrals"].append(str(user.id))
                inviter["spins"] = inviter.get("spins", 0) + 1
                try:
                    await context.bot.send_message(
                        chat_id=int(inviter_id),
                        text=(
                            f"🎉 <b>Chúc mừng!</b> Bạn vừa mời thành công <b>{user.full_name}</b> xác minh đủ 4 kênh!\n"
                            f"🎡 Bạn nhận được <b>+1 Lượt Quay May Mắn</b> (Tổng lượt quay hiện có: <b>{inviter['spins']}</b>)."
                        ),
                        parse_mode="HTML"
                    )
                except Exception:
                    pass

        save_db(db)
        ref_link = f"https://t.me/{BOT_USERNAME}?start={user.id}"
        local_note = f"\n🌐 Mở trực tiếp trên máy bạn: <code>http://127.0.0.1:{LOCAL_PORT}/?uid={user.id}&spins={u_data['spins']}</code>" if not PUBLIC_WEB_URL.strip() else ""
        await query.edit_message_text(
            "🎉 <b>Xác minh thành công!</b> Bạn đã tham gia đầy đủ tất cả kênh và nhóm bắt buộc.\n\n"
            f"🔗 Link mời của bạn: <code>{ref_link}</code>{local_note}\n\n"
            "👇 Bấm nút bên dưới để truy cập ứng dụng giải trí và nhận thưởng:",
            parse_mode="HTML",
            reply_markup=build_verified_keyboard(user.id, u_data["spins"])
        )

    elif query.data == "get_ref_link":
        if not u_data["verified"]:
            await query.edit_message_text(
                "⚠️ Bạn cần tham gia đủ 4 kênh/nhóm và xác minh trước khi lấy link mời!",
                reply_markup=build_join_keyboard()
            )
            return

        ref_link = f"https://t.me/{BOT_USERNAME}?start={user.id}"
        ref_count = len(u_data.get("referrals", []))
        spins = u_data.get("spins", 0)
        text = (
            "🔗 <b>LINK MỜI BẠN BÈ CỦA BẠN:</b>\n"
            f"<code>{ref_link}</code>\n\n"
            "• Mỗi 1 bạn bè bấm vào link và xác minh đủ 4 kênh/nhóm thành công, bạn nhận ngay <b>+1 Lượt Quay May Mắn</b>.\n"
            f"• Đã mời thành công: <b>{ref_count} người</b> | Lượt quay hiện có: <b>{spins} lượt</b>"
        )
        await query.edit_message_text(text, parse_mode="HTML", reply_markup=build_verified_keyboard(user.id, spins))

    elif query.data == "check_stats":
        ref_count = len(u_data.get("referrals", []))
        spins = u_data.get("spins", 0)
        text = (
            f"👤 <b>Tài khoản:</b> {user.full_name} (ID: <code>{user.id}</code>)\n"
            f"✅ <b>Trạng thái:</b> {'Đã xác minh' if u_data['verified'] else 'Chưa xác minh'}\n"
            f"👥 <b>Bạn bè đã mời hợp lệ:</b> {ref_count} người\n"
            f"🎡 <b>Lượt Quay May Mắn:</b> {spins} lượt"
        )
        await query.edit_message_text(text, parse_mode="HTML", reply_markup=build_verified_keyboard(user.id, spins))


async def admin_stats(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id != ADMIN_ID:
        return
    db = load_db()
    total_users = len(db)
    verified_users = sum(1 for u in db.values() if u.get("verified"))
    total_spins = sum(u.get("spins", 0) for u in db.values())
    await update.message.reply_text(
        f"🛠 <b>THỐNG KÊ HỆ THỐNG (ADMIN)</b>\n\n"
        f"• Tổng người dùng: <b>{total_users}</b>\n"
        f"• Đã xác minh đủ 4 kênh: <b>{verified_users}</b>\n"
        f"• Tổng lượt quay hiện có: <b>{total_spins}</b>",
        parse_mode="HTML"
    )


def main():
    web_thread = threading.Thread(target=start_local_web_server, daemon=True)
    web_thread.start()

    app = Application.builder().token(BOT_TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("admin", admin_stats))
    app.add_handler(CallbackQueryHandler(button_handler))
    print("🤖 Bot Telegram @Xacminh_nhanthuong_bot & Web App da san sang!")
    app.run_polling()


if __name__ == "__main__":
    main()
