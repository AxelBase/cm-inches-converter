<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | CM ↔ Inches Converter</title>
  <meta name="description" content="Read how the CM to Inches Converter protects your privacy with a strict no-data-collection policy and fully client-side operation." />
  <meta property="og:title" content="Privacy Policy | CM ↔ Inches Converter" />
  <meta property="og:description" content="Read how the CM to Inches Converter protects your privacy with a strict no-data-collection policy and fully client-side operation." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>CM ↔ Inches Converter</strong>, a lightweight, fully client-side web utility for converting between centimeters and inches. We are committed to the highest standards of privacy. This tool operates <strong>entirely in your browser</strong> using JavaScript — <strong>no data is ever sent to us, to any server, or to any third party</strong>. Because we collect <strong>zero personal information</strong>, this Privacy Policy is short and straightforward.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>We do not collect, store, log, or process any of the following:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — names, email addresses, phone numbers, or any other identifying details</li>
      <li><strong>Measurement Values</strong> — the numbers you enter in the cm or inches fields remain only on your device</li>
      <li><strong>Technical Data</strong> — IP addresses, browser fingerprints, device types, operating systems, or location information</li>
      <li><strong>Usage Analytics</strong> — no page views, session durations, conversion counts, or interaction tracking</li>
      <li><strong>Cookies or Local Identifiers</strong> — no cookies, no tracking pixels, no localStorage or sessionStorage for identification purposes</li>
    </ul>
    <p>All conversion logic executes locally. Your entered values never leave your device.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you visit and use the converter:</p>
    <ul>
      <li>All calculations (division or multiplication by 2.54, rounding to 5 decimal places) happen in your browser’s JavaScript engine</li>
      <li>Input values are held temporarily in component state and cleared when you refresh or close the tab</li>
      <li>No network requests are made after the initial page load (except for static assets like CSS/JS from CDNs)</li>
    </ul>
    <p>This architecture guarantees <strong>maximum privacy</strong> even when entering sensitive or confidential measurements.</p>

    <h2>4. Third-Party Services & CDNs</h2>
    <p>The site uses Bootstrap CSS and JS via public CDNs (jsDelivr). These CDNs may log basic access information (IP, referrer) as part of standard HTTP delivery — this is outside our control and does not include your conversion inputs. We do not use analytics, advertising, or tracking services of any kind.</p>

    <h2>5. Data Security</h2>
    <p>Because we do not collect or store data, there is no database or server-side risk to protect. We recommend you:</p>
    <ul>
      <li>Use a modern, updated browser</li>
      <li>Avoid entering measurements on shared or public devices if privacy is critical</li>
    </ul>

    <h2>6. Children’s Privacy</h2>
    <p>This tool is not directed to children under 13. We do not knowingly collect data from children.</p>

    <h2>7. Changes to This Policy</h2>
    <p>We may update this Privacy Policy occasionally. Any changes will be posted here with an updated effective date.</p>

    <h2>8. Contact</h2>
    <p>Questions about privacy? Reach out via the contact form or email listed on the site (if provided).</p>

    <p class="italic-note">By using the CM ↔ Inches Converter you acknowledge and accept this <strong>zero-data-collection</strong> privacy model.</p>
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