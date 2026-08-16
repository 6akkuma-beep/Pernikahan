<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pernikahan Andi & Sarah</title>
  <style>
    :root {
      --bg-color: #FAF7F2;
      --primary-color: #C86D51;
      --accent-color: #D4A373;
      --text-color: #2C2A29;
      --card-bg: #FFFFFF;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    header {
      text-align: center;
      padding: 50px 20px 20px;
    }

    h1 {
      font-size: 2.5rem;
      color: var(--primary-color);
      margin-bottom: 8px;
      font-weight: 400;
    }

    p.subtitle {
      font-size: 1rem;
      color: var(--accent-color);
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 5px;
    }

    .container {
      width: 90%;
      max-width: 550px;
      margin-bottom: 50px;
    }

    .card {
      background-color: var(--card-bg);
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 10px 25px rgba(200, 109, 81, 0.08);
      margin-bottom: 24px;
      border: 1px solid rgba(212, 163, 115, 0.2);
    }

    .card h2 {
      margin-top: 0;
      color: var(--primary-color);
      font-size: 1.3rem;
      border-bottom: 1px solid rgba(212, 163, 115, 0.2);
      padding-bottom: 10px;
    }

    input[type="text"] {
      width: 100%;
      padding: 12px;
      border: 1px solid #E0E0E0;
      border-radius: 8px;
      box-sizing: border-box;
      margin-bottom: 15px;
      font-size: 1rem;
      outline: none;
    }

    input[type="text"]:focus {
      border-color: var(--primary-color);
    }

    .voice-recorder {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      padding: 20px;
      background: var(--bg-color);
      border-radius: 12px;
    }

    .btn {
      background-color: var(--primary-color);
      color: white;
      border: none;
      padding: 12px 24px;
      border-radius: 30px;
      font-size: 1rem;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .btn:hover {
      background-color: #b05a40;
    }

    .btn:disabled {
      background-color: #ccc;
      cursor: not-allowed;
    }

    .btn-recording {
      background-color: #D9534F;
      animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.05); }
      100% { transform: scale(1); }
    }

    .audio-list {
      display: flex;
      flex-direction: column;
      gap: 15px;
      max-height: 400px;
      overflow-y: auto;
    }

    .audio-item {
      background: var(--bg-color);
      padding: 14px 16px;
      border-radius: 10px;
      border-left: 4px solid var(--primary-color);
    }

    .audio-item strong {
      display: block;
      margin-bottom: 2px;
      color: var(--primary-color);
    }

    .audio-item small {
      display: block;
      color: #777;
      font-size: 0.75rem;
      margin-bottom: 8px;
    }

    audio {
      width: 100%;
      height: 36px;
    }
  </style>
</head>
<body>

  <header>
    <p class="subtitle">Undangan Pernikahan</p>
    <h1>Andi & Sarah</h1>
    <p style="color: #666;">Sabtu, 24 Oktober 2026</p>
  </header>

  <div class="container">
    <!-- Form Kirim Pesan Suara -->
    <div class="card">
      <h2>Kirim Ucapan Suara</h2>
      <input type="text" id="guestName" placeholder="Nama Anda..." required>
      
      <div class="voice-recorder">
        <button id="recordBtn" class="btn">🎙️ Mulai Rekam</button>
        <p id="statusText" style="font-size: 0.85rem; color: #666; margin: 0;">Tekan tombol untuk merekam ucapan.</p>
        <audio id="audioPreview" controls style="display:none;"></audio>
      </div>

      <button id="sendBtn" class="btn" style="width: 100%; margin-top: 15px; display: none;">Kirim Ucapan Suara</button>
    </div>

    <!-- Daftar Ucapan Masuk -->
    <div class="card">
      <h2>Daftar Ucapan Tamu</h2>
      <div id="audioList" class="audio-list">
        <p id="loadingText" style="text-align: center; color: #888;">Memuat ucapan...</p>
      </div>
    </div>
  </div>

  <!-- Firebase SDK (Modular v9/v10) -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
    import { getStorage, ref, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-storage.js";
    import { getFirestore, collection, addDoc, query, orderBy, onSnapshot, serverTimestamp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

    // -------------------------------------------------------------
    // GANTI KOORDINAT DI BAWAH DENGAN CONFIG DARI FIREBASE CONSOLE
    // -------------------------------------------------------------
    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_PROJECT.firebaseapp.com",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_PROJECT.appspot.com",
      messagingSenderId: "YOUR_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    // Inisialisasi Firebase
    const app = initializeApp(firebaseConfig);
    const storage = getStorage(app);
    const db = getFirestore(app);

    // Elemen DOM
    const recordBtn = document.getElementById('recordBtn');
    const sendBtn = document.getElementById('sendBtn');
    const statusText = document.getElementById('statusText');
    const audioPreview = document.getElementById('audioPreview');
    const audioList = document.getElementById('audioList');
    const guestName = document.getElementById('guestName');

    let mediaRecorder;
    let audioChunks = [];
    let audioBlob = null;

    // 1. Logika Perekam Suara
    recordBtn.addEventListener('click', async () => {
      if (!mediaRecorder || mediaRecorder.state === 'inactive') {
        try {
          const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
          mediaRecorder = new MediaRecorder(stream);
          audioChunks = [];

          mediaRecorder.ondataavailable = e => audioChunks.push(e.data);
          mediaRecorder.onstop = () => {
            audioBlob = new Blob(audioChunks, { type: 'audio/webm' });
            const audioUrl = URL.createObjectURL(audioBlob);
            audioPreview.src = audioUrl;
            audioPreview.style.display = 'block';
            sendBtn.style.display = 'block';
          };

          mediaRecorder.start();
          recordBtn.innerText = '⏹️ Hentikan Rekaman';
          recordBtn.classList.add('btn-recording');
          statusText.innerText = 'Merekam suara... Sampaikan ucapan Anda.';
        } catch (err) {
          alert('Izin mikrofon ditolak atau tidak didukung di perangkat ini.');
        }
      } else {
        mediaRecorder.stop();
        recordBtn.innerText = '🔄 Rekam Ulang';
        recordBtn.classList.remove('btn-recording');
        statusText.innerText = 'Rekaman selesai. Dengarkan preview di bawah.';
      }
    });

    // 2. Unggah ke Firebase Storage & Firestore Database
    sendBtn.addEventListener('click', async () => {
      const name = guestName.value.trim();
      if (!name) {
        alert('Harap isi nama Anda terlebih dahulu!');
        return;
      }

      sendBtn.disabled = true;
      sendBtn.innerText = 'Mengirim...';

      try {
        // Unggah Berkas Audio ke Firebase Storage
        const fileName = `voice_notes/${Date.now()}_${name.replace(/\s+/g, '_')}.webm`;
        const storageRef = ref(storage, fileName);
        await uploadBytes(storageRef, audioBlob);
        
        // Ambil URL Akses Audio
        const downloadURL = await getDownloadURL(storageRef);

        // Simpan Data ke Firestore Database
        await addDoc(collection(db, "wishes"), {
          name: name,
          audioUrl: downloadURL,
          createdAt: serverTimestamp()
        });

        // Reset Form
        guestName.value = '';
        audioPreview.style.display = 'none';
        sendBtn.style.display = 'none';
        sendBtn.disabled = false;
        sendBtn.innerText = 'Kirim Ucapan Suara';
        recordBtn.innerText = '🎙️ Mulai Rekam';
        statusText.innerText = 'Terima kasih! Ucapan Anda telah tersimpan.';
      } catch (error) {
        console.error("Gagal mengirim ucapan: ", error);
        alert('Gagal mengirim ucapan, coba lagi nanti.');
        sendBtn.disabled = false;
        sendBtn.innerText = 'Kirim Ucapan Suara';
      }
    });

    // 3. Menampilkan Ucapan Realtime dari Firestore
    const q = query(collection(db, "wishes"), orderBy("createdAt", "desc"));
    onSnapshot(q, (snapshot) => {
      audioList.innerHTML = '';
      if (snapshot.empty) {
        audioList.innerHTML = '<p style="text-align: center; color: #888;">Belum ada ucapan. Jadilah yang pertama!</p>';
        return;
      }

      snapshot.forEach((doc) => {
        const data = doc.data();
        const dateStr = data.createdAt ? new Date(data.createdAt.toDate()).toLocaleString('id-ID', { dateStyle: 'medium', timeStyle: 'short' }) : 'Baru saja';
        
        const audioItem = document.createElement('div');
        audioItem.className = 'audio-item';
        audioItem.innerHTML = `
          <strong>${data.name}</strong>
          <small>${dateStr}</small>
          <audio controls src="${data.audioUrl}"></audio>
        `;
        audioList.appendChild(audioItem);
      });
    });
  </script>
</body>
</html>
