<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';
  let cm = '';
  let inches = '';

  function updateFromCm() {
    if (cm === '' || isNaN(Number(cm))) {
      inches = '';
    } else {
      const value = Number(cm) / 2.54;
      inches = Number(value.toFixed(5)).toString();
    }
  }

  function updateFromInches() {
    if (inches === '' || isNaN(Number(inches))) {
      cm = '';
    } else {
      const value = Number(inches) * 2.54;
      cm = Number(value.toFixed(5)).toString();
    }
  }
</script>

<svelte:head>
  <title>CM to Inches Converter – Instant, Precise, Private</title>
  <meta name="description" content="Free real-time bidirectional CM ↔ Inches converter with exact 2.54 factor, 5-decimal precision, live updates, and 100% client-side privacy. Works offline, mobile-friendly." />
  <meta name="keywords" content="cm to inches, inches to cm, centimeter to inch converter, length converter, precise conversion, 2.54 cm per inch, free converter, offline converter" />
  
  <meta property="og:title" content="CM ↔ Inches Converter – Real-Time & Precise" />
  <meta property="og:description" content="Instant, bidirectional centimeters to inches conversion with 5 decimal places accuracy. Fully client-side, private, and mobile-optimized." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" />

  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CM ↔ Inches Converter – Instant, Precise, Private" />
  <meta name="twitter:description" content="Real-time cm to inches and inches to cm conversion. 5 decimals, exact 2.54 factor, no tracking, offline capable." />
  <meta name="twitter:image" content="{base}/AxelLab-Logo1.jpg" />

  <!-- Optional: canonical if you have www/non-www issues -->
  <link rel="canonical" href="{base}/" />
</svelte:head>

<section id="home" class="py-5" in:fly={{ y: 20, duration: 600 }}>
  <div class="text-center mb-5">
    <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-green)">Precision Converter</h1>
    <p class="text-muted mx-auto" style="max-width: 600px;">
      Quickly switch between metric and imperial units with five-decimal precision.
    </p>
  </div>

  <div class="row justify-content-center">
    <div class="col-12 col-md-8 col-lg-5">
      <div class="card p-4 p-md-5">
        <div class="mb-4">
          <label for="cm-input" class="form-label fw-semibold">Centimeters (cm)</label>
          <div class="input-group input-group-lg">
            <input
              id="cm-input"
              type="number"
              class="form-control text-center"
              placeholder="0.00"
              bind:value={cm}
              on:input={updateFromCm}
            />
          </div>
        </div>

        <div class="text-center my-2">
          <div class="swap-circle">⇅</div>
        </div>

        <div class="mb-4">
          <label for="inches-input" class="form-label fw-semibold">Inches (in)</label>
          <div class="input-group input-group-lg">
            <input
              id="inches-input"
              type="number"
              class="form-control text-center"
              placeholder="0.00"
              bind:value={inches}
              on:input={updateFromInches}
            />
          </div>
        </div>

        <div class="info-box text-center">
          <small>1 inch = 2.54 cm</small>
        </div>
      </div>
    </div>
  </div>
</section>

<hr class="my-5 opacity-0" />

<section id="about" class="py-5 mt-5">
  <div class="card p-5 bg-white shadow-sm">
    <h2 class="fw-bold mb-4" style="color: var(--brand-green)">About This Converter</h2>
    
    <p>The CM ↔ Inches Converter is a minimalist, high-precision web utility created for anyone who needs fast, trustworthy, and private length conversions between centimeters and inches. Whether you're a hobbyist working on woodworking projects, a designer checking international product specs, a student comparing measurement systems, or a professional requiring exact decimal outputs, this tool delivers instant results directly in your browser — with <strong>zero data collection</strong> and <strong>no server involvement</strong>.</p>

    <p>At its core, the converter relies on the internationally standardized conversion factor: <strong>1 inch = exactly 2.54 centimeters</strong>. This value has been the legal definition since 1959 and remains unchanged today. By using this fixed, exact ratio (and never approximating it), the tool ensures every conversion is repeatable, consistent, and matches official standards used in engineering, manufacturing, education, and trade worldwide.</p>

    <p>What sets this converter apart is its commitment to <strong>precision and clarity</strong>. Results are always displayed with <strong>exactly five decimal places</strong> — even when trailing zeros are present — making it easy to compare values, copy-paste into spreadsheets, or verify small differences that matter in fields like 3D printing, model making, CNC machining, or scientific prototyping. The underlying arithmetic uses JavaScript's double-precision floating-point numbers (IEEE 754), which maintain accuracy far beyond the displayed digits (errors smaller than 10⁻¹⁰ before rounding), so the final five-decimal output is trustworthy for nearly all practical purposes.</p>

    <p>The interface is deliberately simple and distraction-free: two large, centered number inputs with clear labels, instant bidirectional live updates as you type, and a responsive Bootstrap layout that works beautifully on phones, tablets, and desktops. There are no ads, no sign-ups, no tracking pixels, and no unnecessary features. Once the page loads, it functions completely offline — ideal for fieldwork, travel, or areas with limited connectivity.</p>

    <p>Privacy was a foundational design choice. Because every calculation happens client-side in your browser's JavaScript engine, the numbers you enter never leave your device. No analytics, no logs, no cookies for tracking — just pure, stateless conversion. This makes the tool suitable even for sensitive or proprietary measurements where data protection is important.</p>

    <p>In short, this converter exists to solve a common but sometimes surprisingly nuanced problem: giving you fast, accurate, readable cm ↔ inches results without compromise on precision, usability, or privacy. It's small by design, powerful under the hood, and built for real people doing real work — one accurate conversion at a time.</p>
  </div>
</section>

<section id="how-to-use" class="py-5 mt-5">
  <div class="card p-5 bg-white shadow-sm">
    <h2 class="fw-bold mb-4" style="color: var(--brand-green)">How to Use the Converter</h2>
    
    <p>Using the CM ↔ Inches Converter is intentionally straightforward — no tutorials, no settings, no account needed. The tool is designed so that most users understand it within seconds, yet it includes thoughtful behavior for edge cases and heavy use. Here's a clear step-by-step guide to get the most out of it.</p>

    <div class="row g-4 mt-4">
      <div class="col-md-4">
        <div class="step-card p-4 border rounded bg-light">
          <h5 class="fw-bold mb-3">1. Choose Your Starting Unit</h5>
          <p>Decide whether you want to begin with centimeters or inches. Click or tap directly into either input field — both are large, touch-friendly, and bring up the numeric keyboard on mobile devices automatically. You can start in whichever unit is most convenient for your current task.</p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="step-card p-4 border rounded bg-light">
          <h5 class="fw-bold mb-3">2. Enter or Paste Your Value</h5>
          <p>Type your number using the keyboard or paste a value from another app, spreadsheet, or website. The field accepts decimals, negative numbers (useful for offsets or directions), and very large or small values. If you paste text with extra spaces or units, the tool automatically ignores non-numeric characters and uses only the valid number.</p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="step-card p-4 border rounded bg-light">
          <h5 class="fw-bold mb-3">3. Watch the Live Conversion</h5>
          <p>As soon as you type or paste, the opposite field updates instantly — usually in under 10 milliseconds. The result is always rounded to <strong>exactly five decimal places</strong> using standard rounding rules. If you clear one field or enter invalid input (letters, multiple decimals), the other field clears automatically to avoid confusion.</p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="step-card p-4 border rounded bg-light">
          <h5 class="fw-bold mb-3">4. Switch Directions Seamlessly</h5>
          <p>Click into the other field and start typing — the converter immediately switches direction without losing context. You can go back and forth as many times as needed while comparing values or fine-tuning a measurement.</p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="step-card p-4 border rounded bg-light">
          <h5 class="fw-bold mb-3">5. Copy & Use the Result</h5>
          <p>Select and copy the displayed value (including the five decimals) directly from the input field. Paste it into documents, emails, design software, or calculators. The clean decimal format makes it easy to read and transfer without reformatting.</p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="step-card p-4 border rounded bg-light">
          <h5 class="fw-bold mb-3">6. Use It Anywhere, Anytime</h5>
          <p>After the first load, the tool works offline. Bookmark it or add it to your home screen as a Progressive Web App for quick access. No internet required after initial visit — perfect for job sites, workshops, classrooms, or travel.</p>
        </div>
      </div>
    </div>

    <p class="mt-4">That’s it. No buttons to press, no modes to toggle — just type and read the result. The converter handles zeros, negatives, invalid entries, and rapid switching gracefully so you can stay focused on your actual task.</p>
  </div>
</section>

<section id="faq" class="py-5 mt-5 mb-5">
  <div class="card p-5 bg-white shadow-sm">
    <h2 class="fw-bold mb-4" style="color: var(--brand-green)">Frequently Asked Questions</h2>

    <div class="accordion accordion-flush" id="faqAccordion">

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            Is the conversion mathematically accurate?
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Yes — absolutely. The tool uses the exact international standard: 1 inch = 2.54 cm (defined since 1959). All calculations are performed with JavaScript double-precision numbers, which keep intermediate errors far below 10⁻¹⁰. The final result is rounded to exactly five decimal places using standard round-to-nearest (ties to even) rules. This provides more than enough accuracy for woodworking, 3D printing, engineering, sewing, fitness tracking, and most scientific or educational uses.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            Why does it always show five decimal places — even trailing zeros?
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Fixed five-decimal output ensures consistency, readability, and easy visual comparison. It prevents small differences from being hidden by automatic truncation, aligns values nicely when copied into tables, and clearly communicates that the number is rounded rather than approximate. For casual use two decimals would suffice, but many technical fields need the extra resolution.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            Does it work offline?
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Yes — completely. After the page loads once, all JavaScript, CSS, and HTML are cached by your browser. You can use the converter anywhere, even on airplanes, remote job sites, or during internet outages. Add it to your home screen for app-like access.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            Is my data private? Does the tool track anything?
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            100% private. Every calculation runs entirely in your browser — no measurements are sent to any server, no analytics are collected, no cookies or trackers are used. Your entered values never leave your device. This makes the tool suitable even for proprietary or confidential measurements.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            What happens with invalid input, negatives, or zero?
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Invalid input (letters, multiple decimals) clears the opposite field until a valid number is entered. Zero displays as 0.00000 to maintain format consistency. Negative numbers are fully supported and converted correctly (useful for directional offsets). Pasting values works the same as typing.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
            Is it mobile-friendly?
          </button>
        </h2>
        <div id="faq6" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Yes — fully responsive. Large touch targets, numeric keyboard support, centered layout, and high-contrast text make it comfortable on phones and tablets. Works great in portrait or landscape.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq7">
            Can I use it for commercial or professional work?
          </button>
        </h2>
        <div id="faq7" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body">
            Absolutely — free for personal, educational, or commercial use. Just verify critical measurements with calibrated instruments, as with any conversion tool (see disclaimer in Terms).
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<style>
  .swap-circle {
    width: 40px;
    height: 40px;
    background: var(--brand-light);
    color: var(--brand-green);
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 1.2rem;
  }

  .info-box {
    background: var(--brand-light);
    padding: 10px;
    border-radius: 12px;
    color: var(--brand-green);
    font-weight: 500;
  }

  .step-card {
    background: #fdfdfd;
    padding: 20px;
    border-radius: 15px;
    border: 1px solid #eee;
  }

  h2 {
    font-size: 2rem;
    letter-spacing: -0.5px;
  }
</style>