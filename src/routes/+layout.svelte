<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';
  
  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;
  
  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar sticky-top shadow-sm">
  <nav class="container d-flex justify-content-between align-items-center py-3">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img me-2" />
        <span class="brand-name">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="coffee-btn d-flex align-items-center gap-2"
          on:click={toggleDropdown}
        >
          <span class="d-none d-md-inline">Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="coffee-dropdown" transition:fly={{ y: 10, duration: 300 }}>
            <div class="dropdown-header-text">Support AxelBase</div>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span>$3</span> Small Coffee
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span>$5</span> Medium Coffee
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span>$10</span> Large Coffee
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amt">
              Custom Amount
            </a>
            <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee" on:click={closeDropdown} class="custom-amount">
              Buy via Crypto (Bitcoin)
            </a>

          </div>
        {/if}
      </div>
    </div>

    <ul class="nav-links d-none d-lg-flex m-0 list-unstyled gap-4">
      <li><a href="{base}/">Home</a></li>
      <li><a href="{base}/#about">About</a></li>
      <li><a href="{base}/#how-to-use">How to Use</a></li>
      <li><a href="{base}/#faq">FAQ</a></li>
      <li><a href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main class="container py-5">
  <slot />
</main>

<footer class="releative custom-footer">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center py-3">
    <p class="m-0">© {currentYear} <strong>AxelBase</strong> CM to Inches Converter</p>
    <div class="d-flex gap-4">
      <a href="{base}/privacy">Privacy</a>
      <a href="{base}/terms">Terms</a>
    </div>
  </div>
</footer>

<style>
  .custom-navbar {
    background: var(--glass-white);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid rgba(1, 93, 82, 0.1);
    z-index: 1050;
  }

  .logo-img {
    height: 38px;
    transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }
  .logo-img:hover { transform: scale(1.1) rotate(5deg); }

  .brand-name {
    font-weight: 700;
    font-size: 1.4rem;
    color: var(--brand-green);
    letter-spacing: -0.5px;
  }

  .coffee-btn {
    background: var(--brand-green);
    color: white;
    border: none;
    padding: 8px 18px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.9rem;
    transition: all 0.3s ease;
  }
  .coffee-btn:hover {
    background: var(--brand-green-hover);
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(1, 93, 82, 0.3);
  }

  .coffee-dropdown {
    position: absolute;
    top: calc(100% + 12px);
    left: 0;
    width: 220px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.15);
    padding: 10px;
    z-index: 100;
    border: 1px solid #f0f0f0;
  }

  .dropdown-header-text {
    font-size: 0.75rem;
    text-transform: uppercase;
    font-weight: 700;
    color: #999;
    padding: 10px 15px 5px;
  }

  .coffee-dropdown a {
    display: flex;
    justify-content: space-between;
    padding: 12px 15px;
    color: #333;
    text-decoration: none;
    border-radius: 12px;
    font-weight: 500;
    transition: all 0.2s;
  }

  .coffee-dropdown a:hover {
    background: var(--brand-light);
    color: var(--brand-green);
    transform: translateX(5px);
  }

  .nav-links a {
    text-decoration: none;
    color: #555;
    font-weight: 500;
    transition: color 0.3s;
    position: relative;
  }

  .nav-links a:hover { color: var(--brand-green); }

  .custom-footer {
    background: var(--glass-white);
    backdrop-filter: blur(10px);
    border-top: 1px solid rgba(1, 93, 82, 0.1);
    font-size: 0.9rem;
  }

  .custom-footer a {
    color: #666;
    text-decoration: none;
  }
  .custom-footer a:hover { color: var(--brand-green); }
</style>