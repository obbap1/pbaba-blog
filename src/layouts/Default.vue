<template>
  <main class="layout" role="main">
    <Header />
    <slot/>
    <Subscribe />
    <div class="footer">
      <div class="footer-links">
        <g-link to="/talks/" class="footer-talks">Talks</g-link>
        <span class="footer-divider" aria-hidden="true"></span>
        <a target="_blank" href="https://medium.com/@_Obbap">Medium</a>
        <a target="_blank" href="https://dev.to/obbap">Dev.to</a>
        <a target="_blank" href="https://twitter.com/paschalobba">Twitter</a>
        <a target="_blank" href="https://github.com/obbap1">Github</a>
      </div>
    </div>
  </main>
</template>

<script>
import Header from "@/components/Header";
import Subscribe from "@/components/Subscribe";

export default {
  components: {
    Header,
    Subscribe
  }
}
</script>

<style lang="scss">
:root {
    --app-background-color: #FFFFFF;
    --app-font-color: black;
    --link-color: black;
    --code-background: #F4F4F4;
    --border-color: #DDDDDD;
    --code-muted: #666666;
    --code-keyword: #B81D28;
    --code-string: #0A3069;
    --code-number: #0550AE;
    --code-function: #7340CC;
    --code-type: #8A3400;
    --footer-link-color: #686868;
}

[theme="dark"] {
    --app-background-color: #000000;
    --app-font-color: white;
    --link-color: white;
    --code-background: #1A1A1A;
    --border-color: #3A3A3A;
    --code-muted: #A0A0A0;
    --code-keyword: #FF7B72;
    --code-string: #A5D6FF;
    --code-number: #79C0FF;
    --code-function: #D2A8FF;
    --code-type: #FFA657;
    --footer-link-color: #ADADAD;
}

[theme="sepia"] {
    --app-background-color: #F1E7D0;
    --app-font-color:#433422;
    --link-color: #004732;
    --code-background: #E6DABF;
    --border-color: #CDBF9F;
    --code-muted: #6B5A45;
    --code-keyword: #9C1420;
    --code-string: #0A3069;
    --code-number: #0A4A8F;
    --code-function: #5F30A8;
    --code-type: #7A2E00;
    --footer-link-color: #686868;
}

body {
  background-color: var(--app-background-color);
  color: var(--app-font-color);
  font-family: "Source Serif 4", Georgia, "Times New Roman", serif;
  margin:0;
  padding:0;
  line-height: 1.6;
  font-size:1.2em;
}
h1, h2, h3, h4 {
  font-weight: 600;
  line-height: 1.25;
}
input {
  font-family: inherit;
}
.layout {
  max-width: 760px;
  margin: 0 auto;
  padding-left: 20px;
  padding-right: 20px;
}
.footer {
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin-top:60px;
  font-size:.8em;
}

.footer a {
  color:var(--footer-link-color);
}

.footer-links a {
  margin:0 4px;
}

.footer .footer-talks {
  margin-left: 0;
  padding: 3px 10px;
  border: 1px solid var(--link-color);
  border-radius: 4px;
  background-color: var(--link-color);
  color: var(--app-background-color);

  &:hover {
    opacity: 0.85;
  }
}

.footer-divider {
  display: inline-block;
  height: 1.2em;
  margin: 0 8px;
  border-left: 1px solid var(--footer-link-color);
  vertical-align: middle;
}

a {
  border-bottom: 1px solid currentColor;
  color: var(--link-color);
  text-decoration: none;

}
a:hover {
  border-bottom-color: currentColor;
  color: var(--footer-link-color);
}

@media only screen and (max-width: 500px) {
  .footer {
    flex-direction: column;
  }

  .header {
    h1 {
      font-size:1em;
    }
  }
}
</style>
