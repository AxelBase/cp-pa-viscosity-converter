<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Why Precision Matters in Viscosity Conversion', 
      description: 'Small rounding differences in cP to Pa·s conversion can impact fluid analysis, lubrication performance, and engineering calculations.',
      category: 'Accuracy' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'Understanding the Relationship Between cP and Pa·s', 
      description: 'Learn how centipoise relates directly to Pascal-seconds and why the 0.001 factor is fundamental in fluid mechanics.',
      category: 'Education'
    },
    { 
      href: '/blog/posts/post3', 
      title: 'How Real-Time Conversion Improves Measurement Reliability', 
      description: 'Instant bidirectional updates reduce manual recalculation errors and ensure consistent viscosity readings.',
      category: 'Tech'
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Five Decimal Precision: When It Actually Matters', 
      description: 'Explore when high precision is essential in viscosity measurements and when lower precision is sufficient.',
      category: 'Engineering'
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Applications of Viscosity Conversion in Real Systems', 
      description: 'From lubrication and hydraulics to food processing, see where accurate unit conversion plays a critical role.',
      category: 'Applications'
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Avoiding Floating-Point Errors in Repeated Conversions', 
      description: 'Understand how rounding consistency prevents cumulative errors when converting viscosity values multiple times.',
      category: 'Math'
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Best Practices for Interpreting Viscosity Values', 
      description: 'Tips for correctly reading, comparing, and applying viscosity data across different unit systems.',
      category: 'Guides'
    }
  ];
</script>

<svelte:head>
  <title>Blog | Viscosity Insights</title>
  <meta name="description" content="In-depth articles about viscosity conversion, precision, and practical applications." />
</svelte:head>

<div class="blog-wrapper">
  <div class="container py-5">
    <header class="blog-header text-center" in:fade={{ duration: 800 }}>
      <span class="badge-accent mb-3">Knowledge Hub</span>
      <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-green)">
        Viscosity Insights
      </h1>
      <p class="subtitle lead text-muted mx-auto" style="max-width: 650px;">
        Technical guides and practical explanations for accurate cP and Pa·s conversion.
      </p>
    </header>

    <div class="posts-grid">
      {#each posts as post, i}
        <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
          <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
            <div class="card-body d-flex flex-column p-4">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <span class="post-category">{post.category}</span>
                <span class="dot"></span>
              </div>
              <h2 class="post-title">{post.title}</h2>
              <p class="post-description flex-grow-1">{post.description}</p>
              <div class="read-more-group">
                <span class="read-more">Read Article</span>
                <span class="arrow">→</span>
              </div>
            </div>
          </a>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  .blog-wrapper {
    background: linear-gradient(180deg, #eef8f2 0%, #fafafa 300px);
    min-height: 100vh;
  }

  .blog-header {
    margin-bottom: 5rem;
    padding-top: 2rem;
  }

  .badge-accent {
    display: inline-block;
    background: rgba(25, 135, 84, 0.1);
    color: var(--brand-green);
    padding: 6px 16px;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  .post-card {
    border: 1px solid rgba(25, 135, 84, 0.05);
    border-radius: 28px;
    background: white;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.03);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 40px rgba(25, 135, 84, 0.1);
    border-color: rgba(25, 135, 84, 0.2);
  }

  .post-category {
    font-size: 0.7rem;
    font-weight: 800;
    color: var(--brand-green);
    text-transform: uppercase;
  }

  .dot {
    height: 6px;
    width: 6px;
    background-color: var(--brand-green);
    border-radius: 50%;
    opacity: 0.3;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: #1a1a1a;
    margin-bottom: 1rem;
  }

  .post-card:hover .post-title {
    color: var(--brand-green);
  }

  .post-description {
    color: #666;
    font-size: 0.95rem;
    margin-bottom: 1.5rem;
  }

  .read-more-group {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: auto;
  }

  .read-more {
    font-weight: 700;
    color: var(--brand-green);
  }

  .arrow {
    color: var(--brand-green);
    transition: transform 0.3s ease;
  }

  .post-card:hover .arrow {
    transform: translateX(5px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>