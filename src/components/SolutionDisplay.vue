<template>
  <div>
    <p>
      <b>Знайдено бінів: {{ solution.bins }}</b>
    </p>
    <p><b>Порядок пакування (за вагою):</b></p>
    <p class="order-text">
      {{ solution.order.map((item) => item.weight).join(" → ") }}
    </p>
    <p><b>Розподіл по бінах:</b></p>
    <div class="bin-layout">
      <div v-for="(bin, index) in solution.layout" :key="index">
        <b>Бін {{ index + 1 }}:</b> [{{
          bin.items.map((item) => item.weight).join(", ")
        }}] (Загальна вага: {{ bin.load }})
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "SolutionDisplay",
  props: {
    // solution: Object // Простіший варіант
    // Більш надійний варіант:
    solution: {
      type: Object,
      required: true,
      default: () => ({ bins: 0, order: [], layout: [] }), // Значення за замовчуванням
    },
  },
};
</script>

<style scoped>
/* Ми переміщуємо стилі, що стосуються ТІЛЬКИ цього компонента, сюди */
.order-text {
  font-family: monospace;
  font-size: 0.95em;
  color: #27ae60;
  word-wrap: break-word;
}
.bin-layout {
  font-family: monospace;
  font-size: 0.9em;
}
</style>
