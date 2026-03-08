<script lang="ts">
  import { base } from '$app/paths';

  const posts = [
    {
      href: '/blog/posts/post1',
      title: 'Introducing the CM ↔ Inches Converter',
      description: 'A simple, privacy-focused, fully client-side tool for instant bidirectional conversion between centimeters and inches with exact 5-decimal-place precision — no data leaves your browser.'
    },
    {
      href: '/blog/posts/post2',
      title: 'The Exact Conversion Factor: Why 2.54 Matters',
      description: 'Understanding the international standard where 1 inch = exactly 2.54 cm, and how this fixed ratio enables reliable, repeatable conversions in any unit converter.'
    },
    {
      href: '/blog/posts/post3',
      title: 'How Live Bidirectional Updates Work',
      description: 'Explore the reactive mechanism that instantly reflects changes: typing in cm updates inches immediately, and vice versa — all handled through efficient event-driven JavaScript logic.'
    },
    {
      href: '/blog/posts/post4',
      title: 'Precision and Rounding to Exactly 5 Decimal Places',
      description: 'Why we use .toFixed(5) for display, how JavaScript’s Number type (IEEE 754 double precision) ensures sub-10⁻¹⁰ accuracy before rounding, and avoiding floating-point surprises in results.'
    },
    {
      href: '/blog/posts/post5',
      title: 'Handling Edge Cases: Empty, Zero, and Invalid Inputs',
      description: 'Best practices for graceful behavior — clearing the opposite field on invalid input, showing "0.00000" when appropriate, and preventing misleading outputs during typing.'
    },
    {
      href: '/blog/posts/post6',
      title: 'Mobile-Friendly Design and Input Best Practices',
      description: 'Large, centered number inputs with step="any", proper labels for accessibility, real-time feedback, and responsive Bootstrap layout — optimized for quick use on phones and tablets.'
    },
    {
      href: '/blog/posts/post7',
      title: 'Performance and Instant Responsiveness',
      description: 'How lightweight event handling (<16 ms updates) and absence of heavy libraries keep the tool fast even on mid-range devices, delivering seamless live conversion without lag.'
    }
  ];
</script>

<svelte:head>
  <title>Blog | CM ↔ Inches Converter Insights</title>
  <meta name="description" content="Articles and guides explaining the technical details, precision, and usage of this real-time centimeters to inches conversion utility." />
</svelte:head>

<div class="container fade-in blog-index">
  <header class="blog-header">
    <h1><i class="bi bi-journal-richtext"></i> Blog: CM ↔ Inches Converter Insights</h1>
    <p class="subtitle">
      In-depth explanations of how this client-side utility delivers accurate, instant, bidirectional cm ↔ inches conversion.
      Learn about the math, precision handling, reactivity, and practical usage tips — all processed entirely in your browser.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post}
      <a href="{base}{post.href}" class="card post-card">
        <div class="card-body">
          <h2 class="post-title">{post.title}</h2>
          <p class="post-description">{post.description}</p>
          <span class="read-more">Read Article →</span>
        </div>
      </a>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .blog-header {
    text-align: center;
    margin-bottom: 3rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 2rem;
  }

  .blog-header h1 {
    font-size: 2.8rem;
    margin-bottom: 1rem;
  }

  .subtitle {
    font-size: 1.1rem;
    color: var(--text-secondary);
    max-width: 700px;
    margin: 0 auto;
    line-height: 1.7;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
  }

  .post-card {
    text-decoration: none;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  .post-card .card-body {
    display: flex;
    flex-direction: column;
    height: 100%;
  }

  .post-title {
    font-size: 1.25rem;
    color: var(--accent-secondary);
    margin-bottom: 0.75rem;
  }

  .post-description {
    color: var(--text-secondary);
    flex-grow: 1;
    margin-bottom: 1rem;
  }

  .read-more {
    color: var(--accent-primary);
    font-weight: 600;
    align-self: flex-start;
    transition: var(--transition-fast);
  }

  .post-card:hover .read-more {
    transform: translateX(5px);
  }
</style>