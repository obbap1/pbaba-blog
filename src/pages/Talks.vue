<template>
  <Layout>
    <h1>Talks</h1>
    <div v-for="{ node } in $page.allTalk.edges" :key="node.id" class="talk-item">
      <a :href="node.slides" target="_blank" rel="noopener">{{ node.title }}</a>
      <span class="talk-item-date">{{ node.date }}</span>
      <a v-if="node.cover" :href="node.slides" target="_blank" rel="noopener" class="talk-item-cover">
        <img :src="node.cover" :alt="`Open the ${node.title} slides`" width="1600" height="900" />
      </a>
    </div>
  </Layout>
</template>

<script>
export default {
  metaInfo: {
    title: "Talks"
  }
};
</script>

<page-query>
query {
  allTalk {
    edges {
      node {
        id
        title
        date (format: "MMM D YYYY")
        slides
        cover
      }
    }
  }
}
</page-query>

<style>
.talk-item {
  margin-bottom: 40px;
}

.talk-item-date {
  margin-left: 10px;
  color: var(--footer-link-color);
  font-size: .8em;
}

.talk-item-cover {
  display: block;
  max-width: 400px;
  margin-top: 12px;
  border: 1px solid var(--border-color);
}

.talk-item-cover img {
  display: block;
  width: 100%;
  height: auto;
}
</style>
