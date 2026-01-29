<template>
  <div>
    <h2>{{ greeting }}</h2>
  </div>
</template>

<script>
export default {
  data() {
    return {
      greeting: "Hello from Greeting Component!",
    };
  },
};
</script>

<style lang="scss" scoped>
h2:hover {
  color: darken( #b233cc,  15%);
}
</style>
