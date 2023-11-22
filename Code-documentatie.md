## Dark theme
Ik ben begonnen met het maken van een dark theme. Hiervoor heb ik een media query gemaakt, hierin classes verandert qua kleuren. 
Ook heb ik in de root kleuren een variabele gegeven, hierdoor hoef ik minder vaak een kleur te veranderen in de css. Het wordt dus eenvoudiger als je root gebruikt zodat als je het wil veranderen je het alleen in de root moet veranderen.

Dit is mijn darktheme code:

```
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
  }
```

Dit is mijn root code: