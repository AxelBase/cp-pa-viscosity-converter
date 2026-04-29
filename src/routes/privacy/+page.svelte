<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Viscosity Converter</title>
  <meta name="description" content="Learn how the Viscosity Converter protects your privacy with a fully client-side, no-data-collection approach." />
  <meta property="og:title" content="Privacy Policy | Viscosity Converter" />
  <meta property="og:description" content="Understand how your data is handled with a privacy-first, client-side viscosity conversion tool." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>
    <p class="post-meta">Effective Date: April 29, 2026</p>

    <h2>1. Overview</h2>
    <p>The <strong>Viscosity Converter</strong> is designed with a strict <strong>privacy-first approach</strong>. This means that your interactions with the tool remain entirely within your own browser. We do not collect or process any personal information, and we intentionally avoid any features that would compromise user privacy.</p>

    <h2>2. Data Collection</h2>
    <p>We do <strong>not collect any data</strong> from users. Specifically, we do not gather <strong>personal details</strong>, <strong>input values</strong>, or <strong>usage information</strong>. All values entered into the converter are handled locally on your device and are never transmitted externally.</p>

    <p>This ensures that your usage remains completely private. There are no logs, no tracking mechanisms, and no storage of your activity beyond the current session.</p>

    <h2>3. Local Processing</h2>
    <p>All calculations are performed <strong>entirely within your browser</strong>. When you input a value in centipoise or Pascal seconds, the conversion happens instantly using local processing. No requests are made to external servers for computation.</p>

    <p>This architecture guarantees that your data remains under your control at all times, providing a high level of security and reliability.</p>

    <h2>4. Third Party Resources</h2>
    <p>The application may use external resources such as styling libraries delivered through public content delivery networks. These resources are used solely for presentation purposes and do not interact with your input data.</p>

    <p>We do not integrate <strong>analytics tools</strong>, <strong>advertising networks</strong>, or any form of behavioral tracking.</p>

    <h2>5. Cookies and Tracking</h2>
    <p>The Viscosity Converter does not use <strong>cookies</strong> or any tracking technologies. Your session is <strong>stateless</strong>, meaning no data persists after you leave the page.</p>

    <h2>6. Security</h2>
    <p>Because no data is stored or transmitted, the risk of data exposure is minimized. However, users are encouraged to follow general best practices such as using secure devices and updated browsers.</p>

    <h2>7. User Responsibility</h2>
    <p>While the tool provides accurate conversions, users remain responsible for how the results are used. Always verify values when precision is critical.</p>

    <h2>8. Updates to Policy</h2>
    <p>This policy may be updated to reflect improvements or changes. Any updates will be clearly displayed with a revised effective date.</p>

    <h2>9. Contact</h2>
    <p>For any questions, please refer to the project repository or contact channel provided on the main page.</p>

    <p class="italic-note"><em>Your privacy is protected by design. No data collected means no data at risk.</em></p>
  </article>
</div>

<style>
  .post-layout { max-width: 800px; padding-top: 2rem; padding-bottom: 4rem; }
  .breadcrumbs { display: flex; gap: 0.5rem; margin-bottom: 1.5rem; font-size: 0.9rem; }
  .prose { line-height: 1.8; }
  .post-meta { font-size: 0.9rem; margin-bottom: 2rem; border-bottom: 1px solid #ddd; padding-bottom: 1rem; }
  h1, h2 { color: var(--brand-green); }
  h1 { font-size: 2.5rem; }
  h2 { margin-top: 2rem; }
  p { margin-bottom: 1.25rem; }
  .italic-note { text-align: center; margin-top: 3rem; }
</style>