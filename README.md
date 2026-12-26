document.getElementById("year").textContent = new Date().getFullYear();

    // Scroll Progress
    window.addEventListener("scroll", () => {
      const h = document.documentElement;
      const pct = (h.scrollTop / (h.scrollHeight - h.clientHeight)) * 100;
      document.getElementById("scrollProgress").style.width = pct + "%";
    });

    // Menu Toggle
    function toggleMenu(open) {
      document.getElementById("navOverlay").classList.toggle("open", open);
    }

    // Typewriter Effect
    const words = ["Software Engineer", "Web Developer", "Problem Solver", "Photoshop Designer"];
    let w = 0, c = 0, del = false;
    const typedEl = document.getElementById("typedWord");

    function typeLoop() {
      const cur = words[w];
      typedEl.textContent = cur.substring(0, c);
      if (!del && c < cur.length) { c++; setTimeout(typeLoop, 85); }
      else if (del && c > 0) { c--; setTimeout(typeLoop, 45); }
      else if (!del && c === cur.length) { del = true; setTimeout(typeLoop, 1400); }
      else { del = false; w = (w + 1) % words.length; setTimeout(typeLoop, 300); }
    }
    typeLoop();

    // Spotlight Hover Effect
    document.querySelectorAll(".spot-card").forEach(card => {
      card.addEventListener("mousemove", e => {
        const rect = card.getBoundingClientRect();
        card.style.setProperty("--mx", `${e.clientX - rect.left}px`);
        card.style.setProperty("--my", `${e.clientY - rect.top}px`);
      });
    });

    // Scroll Reveal
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) entry.target.classList.add("visible");
      });
    }, { threshold: 0.12 });
    document.querySelectorAll(".reveal").forEach(el => observer.observe(el));

    // Demo Modal Controls
    function openDemo(id) { document.getElementById(id).classList.add("open"); }
    function closeDemo(id) { document.getElementById(id).classList.remove("open"); }

    // NavRakshak Demo Logic (Visual Only)
    function triggerNR(title, desc, isEmergency) {
      const box = document.getElementById("nrStatusBox");
      const stTitle = document.getElementById("nrStatusTitle");
      const stSub = document.getElementById("nrStatusSub");
      const log = document.getElementById("nrLog");

      box.classList.toggle("emergency", isEmergency);
      stTitle.style.color = isEmergency ? "#ff4d5e" : "#4ade80";
      stTitle.textContent = title;
      stSub.textContent = desc;

      const time = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      const row = document.createElement("div");
      row.className = "nr-log-item";
      row.innerHTML = `<span>● ${title}</span><span>${time}</span>`;
      log.prepend(row);
    }

    function resetNR() {
      const box = document.getElementById("nrStatusBox");
      box.classList.remove("emergency");
      document.getElementById("nrStatusTitle").style.color = "#4ade80";
      document.getElementById("nrStatusTitle").textContent = "You're Safe";
      document.getElementById("nrStatusSub").textContent = "Navrekha Band Connected (92%)";
    }

    // AutoLink Demo Logic
    let registeredVehicle = "Hyundai Creta (HR26AB1234)";

    function switchALTab(tab) {
      document.getElementById("tabOwner").classList.toggle("active", tab === "owner");
      document.getElementById("tabScanner").classList.toggle("active", tab === "scanner");
      document.getElementById("alOwnerView").style.display = tab === "owner" ? "block" : "none";
      document.getElementById("alScannerView").style.display = tab === "scanner" ? "block" : "none";
    }

    function generateQR() {
      const name = document.getElementById("alName").value.trim() || "Parvesh Kumar";
      const num = document.getElementById("alNumber").value.trim().toUpperCase() || "HR26AB1234";
      const model = document.getElementById("alModel").value.trim() || "Hyundai Creta";
      registeredVehicle = `${model} (${num})`;
      document.getElementById("qrModelDisplay").textContent = `${model} • ${name}`;
      document.getElementById("qrNumDisplay").textContent = `QR ID: ${num}`;
    }

    function scanDemoQR() {
      document.getElementById("foundVehicle").textContent = registeredVehicle;
      document.getElementById("scanResultBox").style.display = "block";
      document.getElementById("alToast").style.display = "none";
    }

    function sendMaskedMsg() {
      const msg = document.getElementById("alMsg").value.trim();
      const reason = document.getElementById("alReason").value;
      const toast = document.getElementById("alToast");
      toast.style.display = "block";

      if (!msg) {
        toast.style.background = "rgba(255, 193, 7, 0.14)";
        toast.style.color = "#fde047";
        toast.textContent = "⚠ Please write a message first.";
        return;
      }

      toast.style.background = "rgba(34, 197, 94, 0.14)";
      toast.style.color = "#4ade80";
      toast.textContent = `✓ Masked "${reason}" alert sent safely without exposing numbers!`;
      document.getElementById("alMsg").value = "";
    }
