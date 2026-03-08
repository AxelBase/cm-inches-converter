<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | CM ↔ Inches Converter</title>
  <meta name="description" content="Understand the terms of use for the CM to Inches Converter – a free, client-side, no-warranty utility." />
  <meta property="og:title" content="Terms and Conditions | CM ↔ Inches Converter" />
  <meta property="og:description" content="Understand the terms of use for the CM to Inches Converter – a free, client-side, no-warranty utility." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>CM ↔ Inches Converter</strong> (the "Service"), you agree to be bound by these Terms and Conditions ("Terms"). If you do not agree, please do not use the Service. These Terms constitute a legally binding agreement between you and the operator of this static web utility.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a free, client-side web application that converts values between centimeters and inches in real time using the exact factor of 1 inch = 2.54 cm. All processing occurs in your browser. No account, registration, or payment is required.</p>

    <h2>3. Permitted Use</h2>
    <p>You may use the Service for:</p>
    <ul>
      <li>Personal, educational, or professional length conversions</li>
      <li>Non-commercial purposes</li>
      <li>Any lawful activity</li>
    </ul>
    <p>You may not:</p>
    <ul>
      <li>Use the Service to harm, harass, or defraud others</li>
      <li>Attempt to reverse-engineer, copy, or redistribute the source code for commercial gain without permission</li>
      <li>Introduce viruses, malware, or disruptive code via any means</li>
    </ul>

    <h2>4. Accuracy & Reliability Disclaimer</h2>
    <p>The Service aims to provide accurate conversions using standard arithmetic and rounding to five decimal places. However, <strong>we provide the Service "as is" without any warranties</strong>, express or implied, including but not limited to accuracy, fitness for a particular purpose, or non-infringement. <strong>We are not responsible for any decisions, damages, losses, or injuries resulting from reliance on the output</strong>. Always verify critical measurements with calibrated tools.</p>

    <h2>5. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any direct, indirect, incidental, consequential, special, or punitive damages arising from your use of (or inability to use) the Service, even if advised of the possibility of such damages.</p>

    <h2>6. Intellectual Property</h2>
    <p>The design, layout, and JavaScript logic are owned by the creator. You may not reproduce or distribute the Service for profit without explicit written permission. Open-source libraries used (e.g. SvelteKit, Bootstrap) retain their own licenses.</p>

    <h2>7. Modifications & Termination</h2>
    <p>We may modify, suspend, or discontinue the Service at any time without notice or liability. These Terms may be updated; continued use after changes constitutes acceptance.</p>

    <h2>8. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site operator resides, without regard to conflict of law principles.</p>

    <h2>9. Entire Agreement</h2>
    <p>These Terms constitute the entire agreement between you and us regarding the Service and supersede all prior understandings.</p>

    <p class="italic-note">Use of the CM ↔ Inches Converter is provided <strong>free of charge</strong> and <strong>as-is</strong>. Thank you for respecting these simple terms.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2{
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>