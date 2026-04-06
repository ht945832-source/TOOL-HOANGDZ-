<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>HOANGDZ TOOL SIÊU CẤP - @tranhoang2286</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Roboto:wght@300;500;900&display=swap" rel="stylesheet">
    <style>
        body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #000; font-family: 'Roboto', sans-serif; }
        
        /* Frame Game Mới */
        #game-frame { width: 100%; height: 100%; border: none; position: absolute; top: 0; left: 0; z-index: 1; }

        /* GIAO DIỆN ROBOT AI */
        #robot-container {
            position: fixed; top: 20%; left: 20px; z-index: 999999;
            display: flex; align-items: center; cursor: move; touch-action: none;
            transition: transform 0.2s;
        }

        #robot-inner {
            display: flex; align-items: center;
            background: rgba(10, 10, 15, 0.9);
            backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
            border-radius: 60px 30px 30px 60px; padding: 8px 25px 8px 8px;
            border: 2px solid rgba(0, 242, 255, 0.5);
            box-shadow: 0 0 40px rgba(0, 242, 255, 0.3);
            position: relative;
        }

        #robot-icon-wrapper { position: relative; width: 65px; height: 65px; margin-right: 15px; }
        #robot-img { width: 100%; height: 100%; border-radius: 50%; filter: drop-shadow(0 0 12px #00f2ff); border: 2px solid #00f2ff; }
        
        .scan-ring {
            position: absolute; top: -5px; left: -5px; width: 75px; height: 75px;
            border: 2px solid #00f2ff; border-radius: 50%;
            animation: scan 1.5s infinite ease-out; pointer-events: none;
        }
        @keyframes scan { 0% { transform: scale(0.7); opacity: 1; } 100% { transform: scale(1.4); opacity: 0; } }

        #robot-info { display: flex; flex-direction: column; min-width: 150px; }
        .info-header { font-family: 'Orbitron'; font-size: 11px; color: #00f2ff; letter-spacing: 1px; margin-bottom: 3px; display: flex; align-items: center; gap: 6px; }
        .info-phien { font-size: 13px; font-weight: 500; color: rgba(255,255,255,0.8); letter-spacing: 1px; }
        .info-predict { font-size: 30px; font-weight: 900; text-transform: uppercase; margin-top: -2px; }

        .res-tai { color: #ff3333; text-shadow: 0 0 25px rgba(255, 51, 51, 0.8); }
        .res-xiu { color: #4d94ff; text-shadow: 0 0 25px rgba(77, 148, 255, 0.8); }
        .res-wait { color: #ffcc00; font-size: 18px; font-family: 'Orbitron'; }

        .close-btn {
            position: absolute; top: -8px; right: -8px; width: 22px; height: 22px;
            background: #ff3333; color: #fff; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 12px; cursor: pointer; border: 2px solid #fff; z-index: 1000;
        }

        #api-status-dot { width: 8px; height: 8px; border-radius: 50%; background: #00ff00; box-shadow: 0 0 10px #00ff00; }

        /* Lời chúc & Thông báo sự cố */
        .admin-contact { font-size: 9px; color: #666; margin-top: 4px; font-style: italic; }
    </style>
</head>
<body>

<iframe id="game-frame" src="https://68gbvn88.bar"></iframe>

<div id="robot-container">
    <div id="robot-inner">
        <div class="close-btn" onclick="this.parentElement.parentElement.style.display='none'">✕</div>
        
        <div id="robot-icon-wrapper">
            <div class="scan-ring"></div>
            <img id="robot-img" src="https://iqai.com/_next/image?url=/gifs/home/robotics.gif&w=828&q=75">
        </div>

        <div id="robot-info">
            <div class="info-header">
                <span id="api-status-dot"></span>
                <span>HOANGDZ AI BOT V2</span>
            </div>
            <div class="info-phien" id="txt-phien">ĐANG KẾT NỐI...</div>
            <div id="txt-predict" class="info-predict res-wait">ANALYZING</div>
            <div class="admin-contact">Sự cố: @tranhoang2286</div>
        </div>
    </div>
</div>

<script>
    // 1. LỜI CHÚC CỰC PHÊ KHI VÀO TOOL
    window.onload = () => {
        const loiChuc = [
            "Chào Đại Gia! Chúc bạn đánh đâu thắng đó, rực rỡ hôm nay nhé! 💰",
            "Hệ thống AI HoangDz đã sẵn sàng. Chúc bạn húp trọn mọi phiên cầu! 🔥",
            "Vạn sự như ý, tỷ sự như mơ, đánh con nào vơ tiền con nấy nhé! 🚀"
        ];
        const randomChuc = loiChuc[Math.floor(Math.random() * loiChuc.length)];
        alert(randomChuc);
    };

    // 2. HỆ THỐNG DI CHUYỂN ROBOT
    const rb = document.getElementById("robot-container");
    let isDrag = false, ox, oy;

    const startDrag = (e) => {
        isDrag = true;
        const c = e.touches ? e.touches[0] : e;
        ox = c.clientX - rb.offsetLeft;
        oy = c.clientY - rb.offsetTop;
    };

    const doDrag = (e) => {
        if (!isDrag) return;
        const c = e.touches ? e.touches[0] : e;
        rb.style.left = (c.clientX - ox) + "px";
        rb.style.top = (c.clientY - oy) + "px";
    };

    const stopDrag = () => isDrag = false;

    rb.addEventListener('mousedown', startDrag);
    rb.addEventListener('touchstart', startDrag);
    window.addEventListener('mousemove', doDrag);
    window.addEventListener('touchmove', doDrag, { passive: false });
    window.addEventListener('mouseup', stopDrag);
    window.addEventListener('touchend', stopDrag);

    // 3. LOGIC API - DỰ ĐOÁN NGAY LẬP TỨC
    const API_URL = "https://api-hoangdz-tool.onrender.com/api/get-data";

    async function fetchData() {
        try {
            // Tăng tốc độ fetch bằng cách khử cache trình duyệt
            const response = await fetch(API_URL, { 
                method: 'GET',
                cache: 'no-cache',
                headers: { 'Content-Type': 'application/json' }
            });

            if(!response.ok) throw new Error("Cảnh báo: Liên hệ @tranhoang2286");

            const data = await response.json();
            
            // Xử lý dữ liệu từ API
            const phien = data.phien_tiep_theo || data.phien || "---";
            const du_doan = data.du_doan;

            // Cập nhật giao diện ngay lập tức
            document.getElementById('txt-phien').innerText = `Phiên: #${phien}`;
            const displayResult = document.getElementById('txt-predict');

            if (du_doan) {
                displayResult.innerText = du_doan;
                // Áp dụng màu sắc cho Tài/Xỉu
                if (du_doan.toLowerCase().includes("tài")) {
                    displayResult.className = "info-predict res-tai";
                } else if (du_doan.toLowerCase().includes("xỉu")) {
                    displayResult.className = "info-predict res-xiu";
                }
            } else {
                displayResult.innerText = "CHỜ CẦU...";
                displayResult.className = "info-predict res-wait";
            }

            // Đèn trạng thái xanh
            document.getElementById('api-status-dot').style.backgroundColor = "#00ff00";
            document.getElementById('api-status-dot').style.boxShadow = "0 0 10px #00ff00";

        } catch (error) {
            console.error(error);
            document.getElementById('api-status-dot').style.backgroundColor = "#ff3333";
            document.getElementById('api-status-dot').style.boxShadow = "0 0 10px #ff3333";
            document.getElementById('txt-predict').innerText = "LỖI KẾT NỐI";
            document.getElementById('txt-predict').className = "info-predict res-wait";
        }
    }

    // Quét API liên tục mỗi 2 giây để đảm bảo nhận kết quả ngay khi có
    setInterval(fetchData, 2000);
    fetchData(); 
</script>

</body>
</html>
