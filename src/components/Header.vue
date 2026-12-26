<template>
  <header class="header">
    <g-link to="/"><h1>📖 </h1></g-link>
    <div class="header-right">
      <g-link to="/talks/">Talks</g-link>
      <ClientOnly>
        <ThemeToggle />
      </ClientOnly>
    </div>
  </header>
</template>

<script>
export default {
  props: ["siteName"],
  components: {
    ThemeToggle: () => import('@/components/ThemeToggle')
  }
};
</script>

<style lang="scss">
  .header {
    display:flex;
    align-items: center;
    justify-content: space-between;
    a {
      color:inherit;
      border-bottom: none;
    }
  }
  .header-right {
    display:flex;
    align-items: center;
    gap: 20px;
  }
</style>
