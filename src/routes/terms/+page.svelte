<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Viscosity Converter</title>
  <meta name="description" content="Read the terms and conditions for using the Viscosity Converter web utility." />
  <meta property="og:title" content="Terms and Conditions | Viscosity Converter" />
  <meta property="og:description" content="Understand the terms governing the use of this viscosity conversion tool." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>
    <p class="post-meta">Effective Date: April 29, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By using the <strong>Viscosity Converter</strong>, you agree to these <strong>Terms and Conditions</strong>. If you do not agree, you should discontinue use of the tool.</p>

    <h2>2. Use of the Tool</h2>
    <p>The converter is provided for <strong>informational and general use</strong>. It is designed to assist with unit conversion between centipoise and Pascal seconds. You may use it freely for personal, educational, or professional purposes.</p>

    <h2>3. Accuracy of Information</h2>
    <p>While the tool aims to provide <strong>highly accurate results</strong>, no guarantee is made regarding absolute precision. Users should verify results when working in environments where exact measurements are critical.</p>

    <p>All outputs are provided <strong>as is</strong>, without warranties of any kind.</p>

    <h2>4. Limitation of Liability</h2>
    <p>We are not liable for any loss, damage, or consequences resulting from the use of this tool. This includes decisions made based on the converted values.</p>

    <p>Use of the converter is entirely at your own risk.</p>

    <h2>5. Intellectual Property</h2>
    <p>The structure, design, and content of this tool are protected. You may not copy or redistribute the application in a way that misrepresents its purpose or origin.</p>

    <h2>6. Availability</h2>
    <p>We aim to keep the tool accessible at all times, but availability is not guaranteed. The service may be updated, modified, or discontinued without notice.</p>

    <h2>7. Prohibited Use</h2>
    <p>You agree not to misuse the tool, including attempting to disrupt its functionality or use it in a way that violates applicable laws.</p>

    <h2>8. Changes to Terms</h2>
    <p>These terms may be updated periodically. Continued use of the tool after changes indicates acceptance of the revised terms.</p>

    <h2>9. Governing Principles</h2>
    <p>These terms are intended to provide a clear and fair framework for usage. They are guided by principles of transparency, simplicity, and user responsibility.</p>

    <p class="italic-note"><em>Use the tool responsibly and verify results when precision matters.</em></p>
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