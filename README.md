<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AutoDrive - Car Sales</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: Arial, sans-serif;
            background: #f0f0f0;
        }

        /* REDEMPTION CODE MODAL */
        .code-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
        }

        .code-modal.show {
            display: flex;
        }

        .code-box {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
            width: 100%;
            max-width: 450px;
            text-align: center;
            position: relative;
        }

        .close-btn {
            position: absolute;
            top: 15px;
            right: 15px;
            background: #e01f1f;
            color: white;
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            font-size: 1.5rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background 0.3s;
        }

        .close-btn:hover {
            background: #b81818;
        }

        .code-box h2 {
            color: #1a4bdb;
            margin-bottom: 20px;
            font-size: 1.5rem;
        }

        .code-box p {
            color: #666;
            margin-bottom: 10px;
            font-size: 0.95rem;
        }

        .warning-banner {
            background: #fff3cd;
            border: 2px solid #ffc107;
            color: #856404;
            padding: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
            font-weight: bold;
            font-size: 0.9rem;
        }

        .warning-banner.danger {
            background: #f8d7da;
            border-color: #e01f1f;
            color: #721c24;
        }

        .warning-banner.locked {
            background: #ff6b6b;
            border-color: #c92a2a;
            color: white;
        }

        .attempt-display {
            font-size: 1.2rem;
            color: #333;
            margin: 15px 0;
            padding: 10px;
            background: #f0f0f0;
            border-radius: 5px;
        }

        .attempt-dots {
            display: flex;
            justify-content: center;
            gap: 8px;
            margin: 10px 0 15px 0;
        }

        .attempt-dot {
            width: 15px;
            height: 15px;
            border-radius: 50%;
            background: #22c55e;
            transition: background 0.3s;
        }

        .attempt-dot.used {
            background: #e01f1f;
        }

        .code-input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            margin: 15px 0;
            letter-spacing: 2px;
            font-family: 'Courier New', monospace;
        }

        .code-input:focus {
            outline: none;
            border-color: #1a4bdb;
        }

        .code-input:disabled {
            background: #f0f0f0;
            cursor: not-allowed;
        }

        .code-submit {
            width: 100%;
            padding: 12px;
            background: #1a4bdb;
            color: white;
            border: none;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            font-size: 1rem;
            transition: background 0.3s;
        }

        .code-submit:hover {
            background: #0d2da5;
        }

        .code-submit:disabled {
            background: #ccc;
            cursor: not-allowed;
        }

        .code-error {
            color: #e01f1f;
            margin-top: 10px;
            display: none;
            font-weight: bold;
            font-size: 0.9rem;
        }

        .code-success {
            color: #22c55e;
            margin-top: 10px;
            display: none;
            font-weight: bold;
            font-size: 0.9rem;
        }

        .locked-message {
            color: white;
            font-size: 1rem;
            margin-top: 15px;
            display: none;
        }

        .timer {
            font-size: 1.1rem;
            color: #e01f1f;
            font-weight: bold;
            margin-top: 10px;
        }

        /* MAIN PAGE */
        header {
            background: white;
            border-bottom: 3px solid #1a4bdb;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: #1a4bdb;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .unlock-btn {
            background: #e01f1f;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.3s;
        }

        .unlock-btn:hover {
            background: #b81818;
        }

        .unlock-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
        }

        .hero {
            background: linear-gradient(135deg, #1a4bdb, #0b1530);
            color: white;
            padding: 40px;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }

        .content {
            max-width: 1200px;
            margin: 30px auto;
            padding: 20px;
        }

        .section-title {
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: #1a4bdb;
        }

        .add-car-btn {
            background: #e01f1f;
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 5px;
            font-size: 1rem;
            cursor: pointer;
            font-weight: bold;
            margin-bottom: 20px;
            display: none;
            transition: background 0.3s;
        }

        .add-car-btn.show {
            display: inline-block;
        }

        .add-car-btn:hover {
            background: #b81818;
        }

        /* MODAL */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.6);
            z-index: 1000;
            align-items: center;
            justify-content: center;
        }

        .modal.show {
            display: flex;
        }

        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 10px;
            width: 100%;
            max-width: 500px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
        }

        .modal-content h2 {
            margin-bottom: 20px;
            color: #1a4bdb;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        .form-group input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }

        .form-group input:focus {
            outline: none;
            border-color: #1a4bdb;
        }

        .modal-btn-group {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }

        .modal-btn-group button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            cursor: pointer;
            font-weight: bold;
        }

        .submit-btn {
            background: #22c55e;
            color: white;
        }

        .submit-btn:hover {
            background: #16a34a;
        }

        .cancel-btn {
            background: #888;
            color: white;
        }

        .cancel-btn:hover {
            background: #666;
        }

        /* CARS GRID */
        .cars-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
        }

        .car-card {
            background: white;
            border: 1px solid #ddd;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .car-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }

        .car-photo {
            width: 100%;
            height: 200px;
            background: #e0e0e0;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #999;
            font-size: 3rem;
        }

        .car-photo img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .car-info {
            padding: 15px;
        }

        .car-name {
            font-size: 1.2rem;
            font-weight: bold;
            margin-bottom: 10px;
            color: #333;
        }

        .car-price {
            font-size: 1.5rem;
            color: #1a4bdb;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .car-actions {
            display: flex;
            gap: 10px;
        }

        .contact-btn {
            flex: 1;
            background: #25D366;
            color: white;
            border: none;
            padding: 10px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.3s;
        }

        .contact-btn:hover {
            background: #1fa652;
        }

        .delete-btn {
            flex: 1;
            background: #e01f1f;
            color: white;
            border: none;
            padding: 10px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.3s;
        }

        .delete-btn:hover {
            background: #b81818;
        }

        .empty-message {
            text-align: center;
            padding: 40px;
            color: #999;
            font-size: 1.2rem;
        }
    </style>
</head>
<body>

<!-- REDEMPTION CODE MODAL -->
<div class="code-modal" id="codeModal">
    <div class="code-box">
        <button class="close-btn" onclick="closeCodeModal()">✕</button>
        <h2>🔐 SELLER UNLOCK</h2>
        <p>Enter the secret code to list cars</p>
        
        <div class="warning-banner" id="warningBanner">
            ⚠️ You have 3 attempts to enter the correct code
        </div>

        <div class="attempt-display">
            Attempts Remaining: <span id="attemptText">3</span>/3
        </div>

        <div class="attempt-dots" id="attemptDots">
            <div class="attempt-dot"></div>
            <div class="attempt-dot"></div>
            <div class="attempt-dot"></div>
        </div>

        <input type="password" id="codeInput" class="code-input" placeholder="••••••••••••••••" maxlength="30">
        
        <button class="code-submit" id="submitBtn" onclick="validateCode()">UNLOCK SELLER MODE</button>
        
        <div class="code-error" id="codeError"></div>
        <div class="code-success" id="codeSuccess"></div>
        
        <div class="locked-message" id="lockedMessage">
            🚫 Too many wrong attempts!<br>
            Locked for: <span class="timer" id="timer">60:00</span>
        </div>
    </div>
</div>

<!-- MAIN PAGE -->
<header>
    <div class="logo">🚗 AUTODRIVE</div>
    <div class="user-info">
        <button class="unlock-btn" id="unlockBtn" onclick="openCodeModal()">🔓 Seller Mode</button>
    </div>
</header>

<div class="hero">
    <h1>DRIVE YOUR DREAM</h1>
    <p>Buy and sell cars easily</p>
</div>

<div class="content">
    <h2 class="section-title">📋 Available Cars</h2>
    <button class="add-car-btn" id="addCarBtn" onclick="openAddCarModal()">+ ADD A CAR FOR SALE</button>
    
    <div class="cars-grid" id="carsGrid">
        <div class="empty-message">No cars listed yet</div>
    </div>
</div>

<!-- ADD CAR MODAL -->
<div class="modal" id="addCarModal">
    <div class="modal-content">
        <h2>📝 List Your Car</h2>
        <div class="form-group">
            <label>Car Name *</label>
            <input type="text" id="carName" placeholder="e.g. 2021 VW Golf GTI">
        </div>
        <div class="form-group">
            <label>Price (R) *</label>
            <input type="number" id="carPrice" placeholder="450000" min="0">
        </div>
        <div class="form-group">
            <label>📷 Photos (Max 3)</label>
            <input type="file" id="carPhotos" accept="image/*" multiple>
        </div>
        <div class="modal-btn-group">
            <button class="submit-btn" onclick="addCar()">✓ POST CAR</button>
            <button class="cancel-btn" onclick="closeAddCarModal()">Cancel</button>
        </div>
    </div>
</div>

<!-- CONTACT MODAL -->
<div class="modal" id="contactModal">
    <div class="modal-content" style="max-width: 400px;">
        <h2 id="contactCarName"></h2>
        <p style="font-size: 1.3rem; color: #1a4bdb; margin: 20px 0; font-weight: bold;" id="contactPrice"></p>
        <a id="whatsappLink" href="#" target="_blank" style="display: block; background: #25D366; color: white; padding: 12px; text-align: center; border-radius: 5px; text-decoration: none; font-weight: bold; margin-bottom: 10px;">💬 Contact via WhatsApp</a>
        <button class="cancel-btn" style="width: 100%;" onclick="closeContactModal()">Close</button>
    </div>
</div>

<script>
    const PHONE = '27684263599';
    const SECRET_CODE = 'AK2024@#Secret$Kwandem'; // CHANGE THIS TO YOUR SECRET CODE!
    const MAX_ATTEMPTS = 3;
    const LOCKOUT_TIME = 3600000; // 1 hour in milliseconds
    
    let cars = JSON.parse(localStorage.getItem('cars') || '[]');
    let isUnlocked = localStorage.getItem('unlockedSeller') === 'true';
    let attemptCount = parseInt(localStorage.getItem('attemptCount') || '0');
    let lockoutTime = parseInt(localStorage.getItem('lockoutTime') || '0');
    let timerInterval = null;

    function openCodeModal() {
        const now = Date.now();
        
        // Check if locked out
        if (lockoutTime && now < lockoutTime) {
            document.getElementById('codeModal').classList.add('show');
            document.getElementById('warningBanner').classList.add('locked');
            document.getElementById('warningBanner').textContent = '🚫 LOCKED - Too many wrong attempts!';
            document.getElementById('codeInput').disabled = true;
            document.getElementById('submitBtn').disabled = true;
            document.getElementById('lockedMessage').style.display = 'block';
            startTimer();
            return;
        }

        // Reset if lockout expired
        if (lockoutTime && now >= lockoutTime) {
            attemptCount = 0;
            lockoutTime = 0;
            localStorage.removeItem('lockoutTime');
            localStorage.setItem('attemptCount', '0');
        }

        document.getElementById('codeModal').classList.add('show');
        document.getElementById('codeInput').value = '';
        document.getElementById('codeInput').disabled = false;
        document.getElementById('submitBtn').disabled = false;
        document.getElementById('codeError').style.display = 'none';
        document.getElementById('codeSuccess').style.display = 'none';
        document.getElementById('lockedMessage').style.display = 'none';
        document.getElementById('warningBanner').classList.remove('locked');
        document.getElementById('warningBanner').classList.remove('danger');
        document.getElementById('warningBanner').textContent = '⚠️ You have 3 attempts to enter the correct code';
        updateAttemptDisplay();
        document.getElementById('codeInput').focus();
    }

    function closeCodeModal() {
        document.getElementById('codeModal').classList.remove('show');
        document.getElementById('codeInput').value = '';
        if (timerInterval) clearInterval(timerInterval);
    }

    function updateAttemptDisplay() {
        const remaining = MAX_ATTEMPTS - attemptCount;
        document.getElementById('attemptText').textContent = remaining;
        
        // Update dots
        const dots = document.querySelectorAll('.attempt-dot');
        dots.forEach((dot, index) => {
            if (index < attemptCount) {
                dot.classList.add('used');
            } else {
                dot.classList.remove('used');
            }
        });
    }

    function validateCode() {
        const code = document.getElementById('codeInput').value;

        if (code === SECRET_CODE) {
            // CORRECT CODE
            isUnlocked = true;
            localStorage.setItem('unlockedSeller', 'true');
            localStorage.setItem('attemptCount', '0');
            localStorage.removeItem('lockoutTime');
            
            document.getElementById('codeSuccess').style.display = 'block';
            document.getElementById('codeSuccess').textContent = '✓ Welcome! Code verified successfully!';
            
            setTimeout(() => {
                closeCodeModal();
                document.getElementById('addCarBtn').classList.add('show');
                document.getElementById('unlockBtn').textContent = '🔒 Seller Mode (Active)';
                document.getElementById('unlockBtn').disabled = true;
                alert('✓ Seller mode unlocked! You can now list cars');
            }, 1500);
        } else {
            // WRONG CODE
            attemptCount++;
            localStorage.setItem('attemptCount', attemptCount.toString());
            
            const remaining = MAX_ATTEMPTS - attemptCount;
            
            if (attemptCount === 1) {
                // First wrong attempt
                document.getElementById('codeError').style.display = 'block';
                document.getElementById('codeError').textContent = '❌ Wrong code! 2 attempts remaining';
                document.getElementById('warningBanner').classList.add('danger');
                document.getElementById('warningBanner').textContent = '⚠️ 2 attempts left before lockout!';
            } else if (attemptCount === 2) {
                // Second wrong attempt
                document.getElementById('codeError').style.display = 'block';
                document.getElementById('codeError').textContent = '❌ Wrong code! 1 attempt remaining';
                document.getElementById('warningBanner').classList.add('danger');
                document.getElementById('warningBanner').textContent = '⚠️ FINAL ATTEMPT - Next wrong try locks you out!';
            } else if (attemptCount >= MAX_ATTEMPTS) {
                // Lockout!
                lockoutTime = Date.now() + LOCKOUT_TIME;
                localStorage.setItem('lockoutTime', lockoutTime.toString());
                
                document.getElementById('codeInput').disabled = true;
                document.getElementById('submitBtn').disabled = true;
                document.getElementById('codeError').style.display = 'none';
                document.getElementById('lockedMessage').style.display = 'block';
                document.getElementById('warningBanner').classList.add('locked');
                document.getElementById('warningBanner').textContent = '🚫 LOCKED - Account suspended for 1 hour!';
                
                startTimer();
                alert('🚫 Too many wrong attempts!\nYour account is locked for 1 hour');
            }
            
            updateAttemptDisplay();
            document.getElementById('codeInput').value = '';
        }
    }

    function startTimer() {
        if (timerInterval) clearInterval(timerInterval);
        
        timerInterval = setInterval(() => {
            const now = Date.now();
            const remaining = lockoutTime - now;
            
            if (remaining <= 0) {
                clearInterval(timerInterval);
                closeCodeModal();
                attemptCount = 0;
                lockoutTime = 0;
                localStorage.setItem('attemptCount', '0');
                localStorage.removeItem('lockoutTime');
                alert('🔓 Account unlocked! You can try again now');
                return;
            }
            
            const minutes = Math.floor(remaining / 60000);
            const seconds = Math.floor((remaining % 60000) / 1000);
            document.getElementById('timer').textContent = 
                `${minutes}:${seconds.toString().padStart(2, '0')}`;
        }, 1000);
    }

    function openAddCarModal() {
        if (!isUnlocked) {
            alert('Please unlock seller mode first');
            return;
        }
        document.getElementById('addCarModal').classList.add('show');
    }

    function closeAddCarModal() {
        document.getElementById('addCarModal').classList.remove('show');
        document.getElementById('carName').value = '';
        document.getElementById('carPrice').value = '';
        document.getElementById('carPhotos').value = '';
    }

    async function addCar() {
        const name = document.getElementById('carName').value.trim();
        const price = document.getElementById('carPrice').value;
        const photoInput = document.getElementById('carPhotos');

        if (!name) {
            alert('Please enter car name');
            return;
        }
        if (!price) {
            alert('Please enter price');
            return;
        }

        let photos = [];
        if (photoInput.files.length > 0) {
            for (let i = 0; i < Math.min(3, photoInput.files.length); i++) {
                const file = photoInput.files[i];
                const reader = new FileReader();
                await new Promise((resolve) => {
                    reader.onload = (e) => {
                        photos.push(e.target.result);
                        resolve();
                    };
                    reader.readAsDataURL(file);
                });
            }
        }

        const car = {
            id: Date.now(),
            name: name,
            price: parseInt(price).toLocaleString('en-ZA'),
            photos: photos
        };

        cars.unshift(car);
        localStorage.setItem('cars', JSON.stringify(cars));
        
        closeAddCarModal();
        renderCars();
        alert('✓ Car posted successfully!');
    }

    function deleteCar(id) {
        if (confirm('Remove this car listing?')) {
            cars = cars.filter(car => car.id !== id);
            localStorage.setItem('cars', JSON.stringify(cars));
            renderCars();
        }
    }

    function openContactModal(car) {
        document.getElementById('contactCarName').textContent = car.name;
        document.getElementById('contactPrice').textContent = 'R ' + car.price;
        const msg = encodeURIComponent(`Hi, I'm interested in the ${car.name} for R${car.price}. Is it still available?`);
        document.getElementById('whatsappLink').href = `https://wa.me/${PHONE}?text=${msg}`;
        document.getElementById('contactModal').classList.add('show');
    }

    function closeContactModal() {
        document.getElementById('contactModal').classList.remove('show');
    }

    function renderCars() {
        const carsGrid = document.getElementById('carsGrid');
        
        if (cars.length === 0) {
            carsGrid.innerHTML = '<div class="empty-message">No cars listed yet</div>';
            return;
        }

        carsGrid.innerHTML = cars.map(car => `
            <div class="car-card">
                <div class="car-photo">
                    ${car.photos && car.photos.length > 0 
                        ? `<img src="${car.photos[0]}" alt="${car.name}">` 
                        : '📷'}
                </div>
                <div class="car-info">
                    <div class="car-name">${car.name}</div>
                    <div class="car-price">R ${car.price}</div>
                    <div class="car-actions">
                        <button class="contact-btn" onclick="openContactModal({name: '${car.name}', price: '${car.price}'})">💬 Chat</button>
                        ${isUnlocked ? `<button class="delete-btn" onclick="deleteCar(${car.id})">🗑️ Delete</button>` : ''}
                    </div>
                </div>
            </div>
        `).join('');
    }

    // Allow Enter key to submit code
    document.addEventListener('keypress', (e) => {
        if (e.key === 'Enter' && document.getElementById('codeModal').classList.contains('show')) {
            validateCode();
        }
    });

    // Check if already unlocked
    window.addEventListener('load', () => {
        renderCars();
        if (isUnlocked) {
            document.getElementById('addCarBtn').classList.add('show');
            document.getElementById('unlockBtn').textContent = '🔒 Seller Mode (Active)';
            document.getElementById('unlockBtn').disabled = true;
        }
    });
</script>

</body>
</html>
