## Code
Ik ben begonnen met het maken van een dark theme. Hiervoor heb ik een media query gemaakt, hierin classes verandert qua kleuren. 
Ook heb ik in de root kleuren een variabele gegeven, hierdoor hoef ik minder vaak een kleur te veranderen in de css. Het wordt dus eenvoudiger als je root gebruikt zodat als je het wil veranderen je het alleen in de root moet veranderen.

Dit is mijn root code:

```
  :root {

    /* Buttons from most light (100) to dark */
    --btn-100:#00BFFF;
    --btn-200:#00a2e0;
    --btn-300:#00619a;

    /* Text */
    --text-100:#ffffff;
    --text-200:#5c5c5c;
    --text-300: #333333;
    --text-400: #042c38;
    --text-not-allowed: #661212;
    --text-allowed: #0d4a0d;


    /* Background colors from most light (100) to dark */
    --bg-100:#E6F7FF;
    --bg-200:#dcedf5;
    --bg-300:#b4c4cc;
    --bg-not-allowed: #df5151;
    --bg-allowed: #52e352;

    /* Spatwater colors */
    --glacier: #7faec5;
    --alabaster: #fafafa;
    --soft-green: #4ecd5d;
    --river-bed: #384b61;
    --cool-grey: #919ea1;
    --blue-bayoux: #44686f;

    /* Style */
    font-size: 1em;

    /* Darkmode colors from most light (100) to dark */
    --primary-100: #ffffff;
    --primary-200: grey;
    --primary-300: darkgrey;
```
Variabeles voor alles wat ik meerdere keren gebruik.
Ik heb variabelen een nummer gegeven (begint vanaf 100), zodat je een indicatie hebt van hoe dik/donker iets is.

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
Zoals je ziet heb ik alles een variabele gegeven in de darktheme.

Dit is mijn root code:

```
  :root {

    /* Buttons from most light (100) to dark */
    --btn-100:#00BFFF;
    --btn-200:#00a2e0;
    --btn-300:#00619a;

    /* Text */
    --text-100:#ffffff;
    --text-200:#5c5c5c;
    --text-300: #333333;
    --text-400: #042c38;
    --text-not-allowed: #661212;
    --text-allowed: #0d4a0d;


    /* Background colors from most light (100) to dark */
    --bg-100:#E6F7FF;
    --bg-200:#dcedf5;
    --bg-300:#b4c4cc;
    --bg-not-allowed: #df5151;
    --bg-allowed: #52e352;

    /* Spatwater colors */
    --glacier: #7faec5;
    --alabaster: #fafafa;
    --soft-green: #4ecd5d;
    --river-bed: #384b61;
    --cool-grey: #919ea1;
    --blue-bayoux: #44686f;

    /* Style */
    font-size: 1em;

    /* Darkmode colors from most light (100) to dark */
    --primary-100: #ffffff;
    --primary-200: grey;
    --primary-300: darkgrey;
```
Variabeles voor alles wat ik meerdere keren gebruik.
Ik heb variabelen een nummer gegeven (begint vanaf 100), zodat je een indicatie hebt van hoe dik/donker iets is.

## Light theme:
![image](https://github.com/yassirog/look-and-feel-custom-properties/assets/144006281/a246c48a-e599-47b9-9e1d-136b8bbc0af2)

## Dark theme:
![image](https://github.com/yassirog/look-and-feel-custom-properties/assets/144006281/b1206cdc-149a-4772-99b3-aca025392c5c)
