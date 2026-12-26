<template>
  <Layout>
    <h1>Talks</h1>
    <div v-for="{ node } in $page.allTalk.edges" :key="node.id" class="talk-item">
      <a :href="node.slides" target="_blank" rel="noopener">{{ node.title }}</a>
      <span class="talk-item-date">{{ node.date }}</span>
      <p v-if="node.description">{{ node.description }}</p>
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
        description
        date (format: "MMM D YYYY")
        slides
      }
    }
  }
}
</page-query>

<style>
.talk-item {
  margin-bottom: 20px;
}

.talk-item p {
  margin: 0;
}

.talk-item-date {
  margin-left: 10px;
  color: var(--footer-link-color);
  font-size: .8em;
}
</style>
