<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>How Live Bidirectional Updates Work | CM Inches Insights</title>
  <meta name="description" content="Understand the reactive system that powers instant two-way conversion: type in one field and see the other update immediately with perfect synchronization." />
  <meta property="og:title" content="How Live Bidirectional Updates Work | CM Inches Insights" />
  <meta property="og:description" content="Understand the reactive system that powers instant two-way conversion: type in one field and see the other update immediately with perfect synchronization." />
  <meta property="og:url" content="{base}/blog/posts/post3" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>How Live Bidirectional Updates Work</p>
  </div>

  <article class="prose">
    <h1>How Live Bidirectional Updates Work</h1>
    
    <p class="post-meta">Published: March 15, 2026</p>
    
    <p>One of the most satisfying parts of using this converter is the feeling that both fields stay perfectly in sync. You type a number in the centimeters box and the inches value appears instantly. You switch to inches and centimeters updates just as fast. This seamless experience comes from careful design of event handling and state management inside the browser.</p>
    
    <h2>The Basic Mechanism</h2>
    <p>Each input field listens for every keystroke through the standard input event. When you type, the tool reads the current value of the active field, performs the conversion using the 2.54 factor, rounds the result to exactly five decimal places, and immediately writes the new value into the other field. Because updates happen only when the user types, there is no unnecessary calculation running in the background.</p>
    
    <h2>Avoiding Update Loops</h2>
    <p>If both fields updated each other without any control, the tool could enter an infinite loop of tiny rounding changes. To prevent this, the converter tracks which field the user last edited. It only recalculates from the currently active field and ignores changes coming from the passive field. This simple direction check keeps everything stable and predictable.</p>
    
    <h3>Behavior When Typing</h3>
    <ul>
      <li>Focus centimeters → type → inches updates instantly</li>
      <li>Focus inches → type → centimeters updates instantly</li>
      <li>Delete everything in one field → opposite field clears automatically</li>
      <li>Enter invalid characters → opposite field stays blank until valid number appears</li>
    </ul>
    
    <h2>Why It Feels Instant</h2>
    <p>All math and DOM updates occur in a single browser thread within a few milliseconds. Modern devices handle these operations so quickly that you perceive the change as happening at the same moment you press a key. No delays from network calls or heavy libraries interfere.</p>
    
    <h2>Edge Cases Handled Gracefully</h2>
    <p>Pasting a long number works the same way as typing digit by digit. Negative values are accepted and converted correctly since length conversions remain valid in both directions. Extremely large or small numbers stay accurate until JavaScript number limits are reached, far beyond typical real-world use.</p>
    
    <h2>FAQ</h2>
    <details>
      <summary>What happens if I paste a value?</summary>
      <p>Pasting triggers the same instant conversion as typing. The opposite field updates right away.</p>
    </details>
    <details>
      <summary>Does it support scientific notation?</summary>
      <p>The input accepts it, but the display always shows normal decimal format with five places for readability.</p>
    </details>
    <details>
      <summary>Why not auto-focus one field?</summary>
      <p>Letting the user choose which unit to enter first feels more natural and flexible.</p>
    </details>
    
    <p class="italic-note">Continue reading the next post to learn exactly how five-decimal rounding is applied and why it matters.</p>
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