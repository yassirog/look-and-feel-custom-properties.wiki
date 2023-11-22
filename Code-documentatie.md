## Dark thema
Ik ben begonnen met het maken van een dark thema. Hiervoor heb ik een media query gemaakt, hierin classes verandert qua kleuren. 

`  /* darkmode */

  @media (prefers-color-scheme: dark) {
    .right-article {
      background-color: var(--primary-200);
      color: var(--primary-100);
    }

    h2 {
      color: var(--primary-100);
    }

    .nav-list .nav-item a {
      color: var(--primary-100);
    }

    .left-article, h1, a {
      background-color: var(--primary-300);
      color: var(--primary-100)
    }
  }`