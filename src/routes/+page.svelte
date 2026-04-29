<script>
  import { base } from '$app/paths';

  import { fly } from 'svelte/transition';

  let cp = '';
  let pas = '';

  function updateFromCp() {
    if (cp === '' || isNaN(Number(cp))) {
      pas = '';
    } else {
      const value = Number(cp) * 0.001;
      pas = Number(value.toFixed(5)).toString();
    }
  }

  function updateFromPas() {
    if (pas === '' || isNaN(Number(pas))) {
      cp = '';
    } else {
      const value = Number(pas) * 1000;
      cp = Number(value.toFixed(5)).toString();
    }
  }
</script>

<svelte:head>
  <title>AxelBase | Viscosity Converter Tools</title>
  <meta name="description" content="AxelBase provides high precision engineering tools including a real-time viscosity converter for centipoise and Pascal-seconds." />
  <meta name="robots" content="index, follow" />

  <!-- Google Search Console / SEO Meta Tags -->
  <meta name="keywords" content="viscosity converter, cP to Pa.s, Pascal second converter, centipoise conversion, fluid dynamics tool, engineering calculator" />
  <meta name="author" content="AxelBase" />

  <!-- Open Graph -->
  <meta property="og:title" content="AxelBase | Viscosity Converter Tools" />
  <meta property="og:description" content="High precision real-time viscosity conversion between centipoise and Pascal-seconds." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />

  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<section id="home" class="py-5" in:fly={{ y: 30, duration: 800 }}>
  <div class="container">
    <div class="text-center mb-5">
      <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-khaki)">
        Viscosity Converter
      </h1>
      <p class="text-muted mx-auto" style="max-width: 600px;">
        High-precision conversion between Centipoise and Pascal-seconds.
      </p>
    </div>

    <div class="row justify-content-center">
      <div class="col-12 col-md-8 col-lg-5">
        <div class="card p-4 p-md-5">
          
          <div class="mb-4">
            <label for="cp-input" class="form-label fw-bold small text-uppercase tracking-wider">Centipoise (cP)</label>
            <input
              id="cp-input"
              type="number"
              class="form-control form-control-lg text-center bubbly-hover"
              placeholder="0.00000"
              bind:value={cp}
              on:input={updateFromCp}
            />
          </div>

          <div class="text-center my-3">
            <div class="swap-icon">⇅</div>
          </div>

          <div class="mb-4">
            <label for="pas-input" class="form-label fw-bold small text-uppercase tracking-wider">Pascal-second (Pa·s)</label>
            <input
              id="pas-input"
              type="number"
              class="form-control form-control-lg text-center bubbly-hover"
              placeholder="0.00000"
              bind:value={pas}
              on:input={updateFromPas}
            />
          </div>

          <div class="info-badge text-center">
            1 cP = 0.001 Pa·s
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT SECTION -->
<section id="about" class="py-5 bg-white">
  <div class="container text-center py-5">
    <h2 class="fw-bold mb-4" style="color: var(--brand-khaki)">About AxelBase</h2>

    <p class="text-muted mx-auto" style="max-width: 800px; text-align: left; line-height: 1.8;">
      AxelBase is a focused platform built around precision-driven engineering utilities designed for students, technicians, engineers, and researchers who require reliable and immediate computational tools. The viscosity converter is one of the core tools in this ecosystem, built specifically to handle conversions between centipoise and Pascal-seconds with high numerical accuracy and stability.
    </p>

    <p class="text-muted mx-auto" style="max-width: 800px; text-align: left; line-height: 1.8;">
      Viscosity plays a critical role in fluid dynamics, affecting how liquids resist motion and how they behave under different physical conditions. In industrial applications, even minor miscalculations in viscosity conversion can lead to inefficiencies in lubrication systems, hydraulic machinery, chemical processing, and material design. AxelBase addresses this by ensuring that every conversion is computed instantly and consistently at a high level of precision.
    </p>

    <p class="text-muted mx-auto" style="max-width: 800px; text-align: left; line-height: 1.8;">
      Unlike traditional tools that rely on static calculations or manual input conversion, AxelBase tools are designed around real-time responsiveness. This means that as values are entered, results are updated instantly without delay or intermediate rounding errors. This approach ensures that users can trust the output without needing to recheck or recalculate values manually.
    </p>

    <p class="text-muted mx-auto" style="max-width: 800px; text-align: left; line-height: 1.8;">
      The system prioritizes clarity and minimalism. Instead of overwhelming users with unnecessary options or complex interfaces, AxelBase focuses on direct input-output relationships that are easy to understand and apply. This makes it suitable not only for professional environments but also for educational contexts where learning unit relationships is essential.
    </p>

    <p class="text-muted mx-auto" style="max-width: 800px; text-align: left; line-height: 1.8;">
      Overall, AxelBase represents a commitment to precision, reliability, and usability in scientific and engineering tools. The viscosity converter is a foundational example of how simple interfaces combined with accurate computation can significantly improve workflow efficiency and reduce human error in technical tasks.
    </p>
  </div>
</section>

<!-- HOW TO USE SECTION -->
<section id="how-to-use" class="py-5">
  <div class="container py-5">
    <h2 class="fw-bold mb-4 text-center" style="color: var(--brand-khaki)">How to use</h2>

    <p class="text-muted mx-auto mb-5" style="max-width: 850px; line-height: 1.8; text-align: left;">
      The viscosity converter is designed to be intuitive and immediate, requiring no prior setup or configuration. It allows users to perform bidirectional conversions between centipoise and Pascal-seconds simply by entering a value into either field. The system automatically detects the input source and updates the corresponding output in real time.
      <br><br>
      To begin, the user enters a numerical value into either the centipoise or Pascal-second input field. As soon as typing begins, the tool processes the input instantly using predefined conversion logic. This eliminates the need for buttons or manual submission, ensuring a smooth and continuous workflow.
      <br><br>
      If a value is entered in centipoise, the system converts it into Pascal-seconds using a fixed mathematical relationship. Conversely, if a value is entered in Pascal-seconds, it is converted back into centipoise. This bidirectional structure ensures flexibility, allowing users to work from either unit depending on their reference data.
      <br><br>
      The results are displayed with a fixed precision of five decimal places. This level of accuracy is chosen to balance readability with technical reliability, making it suitable for both quick estimations and more detailed engineering use cases. The system automatically handles formatting, ensuring that results remain clean and consistent.
      <br><br>
      Users can modify values freely, and the converter will continuously update without requiring page refreshes. This real time behavior helps reduce calculation errors and supports faster decision making. It is especially useful in scenarios where values are being adjusted repeatedly for comparison or analysis.
      <br><br>
      In summary, the tool is designed to remove friction from the conversion process. By combining instant feedback, bidirectional input handling, and controlled precision, it ensures that users can focus on interpretation rather than calculation.
    </p>

    <div class="row g-4 text-center">
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-2">1</div>
          <h6>Enter Value</h6>
          <p class="small text-muted">Type your viscosity value into either the cP or Pa·s field.</p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-2">2</div>
          <h6>Instant Result</h6>
          <p class="small text-muted">The conversion updates immediately as you type.</p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-2">3</div>
          <h6>Precision Output</h6>
          <p class="small text-muted">Results are displayed with consistent five decimal accuracy.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FAQ SECTION -->
<section id="faq" class="py-5 bg-white">
  <div class="container py-5">
    <h2 class="fw-bold mb-5 text-center" style="color: var(--brand-khaki)">Frequently Asked Questions</h2>

    <div class="row justify-content-center">
      <div class="col-lg-8">

        <div class="mb-4">
          <h6 class="fw-bold">What is centipoise used for?</h6>
          <p class="text-muted">
            Centipoise is commonly used to measure the viscosity of liquids in practical engineering and industrial applications. It represents how resistant a fluid is to flow and is often used in lubrication, chemical processing, and material science contexts where moderate scale numerical values are easier to interpret.
          </p>
        </div>

        <div class="mb-4">
          <h6 class="fw-bold">Why is Pascal-second important?</h6>
          <p class="text-muted">
            Pascal-second is the SI unit of dynamic viscosity and is used in scientific and engineering disciplines where standardized measurement is required. It ensures consistency across international systems and allows viscosity data to be integrated into broader physical models and calculations.
          </p>
        </div>

        <div class="mb-4">
          <h6 class="fw-bold">Why does the converter use real time updates?</h6>
          <p class="text-muted">
            Real time updates eliminate the need for manual calculation or submission. This reduces errors and allows users to immediately see how changes in one unit affect the other. It improves efficiency and provides a smoother workflow when working with multiple values.
          </p>
        </div>

        <div class="mb-4">
          <h6 class="fw-bold">How accurate are the results?</h6>
          <p class="text-muted">
            The converter uses fixed precision formatting to ensure results are consistent up to five decimal places. This level of accuracy is sufficient for most engineering and scientific applications while maintaining readability and stability across repeated conversions.
          </p>
        </div>

        <div class="mb-4">
          <h6 class="fw-bold">Can this tool be used professionally?</h6>
          <p class="text-muted">
            Yes, the tool is designed for both educational and professional use. It provides reliable conversions suitable for engineering workflows, laboratory analysis, and industrial applications where quick and accurate unit conversion is required.
          </p>
        </div>

      </div>
    </div>
  </div>
</section>
<style>
  .swap-icon {
    width: 50px;
    height: 50px;
    background: var(--brand-khaki-light);
    color: var(--brand-khaki);
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    font-weight: bold;
    box-shadow: 0 5px 15px rgba(106, 95, 49, 0.1);
  }

  .info-badge {
    background: var(--brand-khaki-light);
    color: var(--brand-khaki);
    padding: 12px;
    border-radius: 15px;
    font-weight: 600;
    font-size: 0.9rem;
  }

  section {
    scroll-margin-top: 80px; /* Prevents sticky nav from covering section headers */
  }
</style>