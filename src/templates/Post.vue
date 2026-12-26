<template>
  <Layout>
    <div class="article">
      <h1 class="article-title">{{ $page.post.title }}</h1>
      <p class="article-date">
        {{ $page.post.date }} · <i>{{ $page.post.timeToRead }} min read</i>
      </p>
      <article v-html="$page.post.content" />
    </div>
  </Layout>
</template>

<script>
import Header from "@/components/Header";
export default {
  components: {
    Header,
  },
  metaInfo() {
    return {
      meta: [
        { name: "twitter:title", content: this.$page.post.title },
        { name: "twitter:card", content: "summary_large_image" },
        {
          name: "twitter:description",
          content: this.$page.post.description,
        },

        {
          name: "twitter:site",
          content: "https://twitter.com/_Obbap",
        },
        {
          name: "twitter:creator",
          content: "https://twitter.com/_Obbap",
        },
        { name: "twitter:image", content: this.$page.post.image },
      ],
      script: [{ src: "https://platform.twitter.com/widgets.js", async: true }],
    };
  },
};
</script>


<page-query>
query Post ($path: String!) {
  metadata {
    siteName
    siteDescription
  }
   post: post (path: $path) {
    id
    title
    content
    date (format: "D MMMM YYYY")
    timeToRead 
    image
    description
  }
}
</page-query>

<style>
.article {
  margin-top: 15px;
}

.article-title {
  margin-bottom: 0;
}

.article-date {
  color: var(--app-font-color);
  margin-top: 0;
  font-size: 0.8em;
}

.article blockquote {
  padding: 10px 20px;
  margin: 0 0 20px;
  font-size: 17.5px;
  border-left: 5px solid var(--border-color);
}

.article table {
  width: 100%;
  max-width: 100%;
  margin-bottom: 20px;
}

.article th {
  vertical-align: bottom;
  border-bottom: 2px solid var(--border-color);
}

.article td {
  border-top: 1px solid var(--border-color);
  padding: 8px;
  line-height: 1.42857143;
  vertical-align: top;
}

.article tr:nth-child(odd) td {
  background-color: var(--code-background);
}

/* Code colors per theme (set in Default.vue), overriding the Prism theme imported in main.js */
.article pre[class*="language-"],
.article :not(pre) > code[class*="language-"] {
  background: var(--code-background);
}

.article pre[class*="language-"],
.article code[class*="language-"],
.article code[class*="language-"] .token {
  color: var(--app-font-color);
  text-shadow: none;
}

.article code[class*="language-"] .token {
  background: none;
}

.article code[class*="language-"] .token.comment,
.article code[class*="language-"] .token.punctuation {
  color: var(--code-muted);
}

.article code[class*="language-"] .token.comment {
  font-style: italic;
}

.article code[class*="language-"] .token.keyword,
.article code[class*="language-"] .token.atrule,
.article code[class*="language-"] .token.important {
  color: var(--code-keyword);
}

.article code[class*="language-"] .token.string,
.article code[class*="language-"] .token.char,
.article code[class*="language-"] .token.attr-value,
.article code[class*="language-"] .token.regex,
.article code[class*="language-"] .token.url {
  color: var(--code-string);
}

.article code[class*="language-"] .token.number,
.article code[class*="language-"] .token.boolean,
.article code[class*="language-"] .token.constant,
.article code[class*="language-"] .token.symbol,
.article code[class*="language-"] .token.property {
  color: var(--code-number);
}

.article code[class*="language-"] .token.function,
.article code[class*="language-"] .token.macro {
  color: var(--code-function);
}

.article code[class*="language-"] .token.class-name,
.article code[class*="language-"] .token.builtin,
.article code[class*="language-"] .token.tag,
.article code[class*="language-"] .token.selector,
.article code[class*="language-"] .token.attr-name {
  color: var(--code-type);
}

.article img {
  margin: auto;
  width: 80%;
  display: block;
  margin: 10px auto;
}
</style>
