<template>
  <div id="app">
    <h1>Візуалізація алгоритму ACO (MMAS) для задачі Bin Packing</h1>

    <div class="controls">
      <button @click="startAlgorithm" :disabled="isRunning">
        {{ isRunning ? "Працюємо..." : "Запустити алгоритм" }}
      </button>
      <div id="statusIndicator" :class="statusClass">
        {{ statusText }}
      </div>
    </div>

    <div class="config-container">
      <div class="config-box">
        <h3>Параметри алгоритму</h3>
        <div class="config-item">
          <label for="ants">К-ть мурах:</label>
          <input
            type="number"
            id="ants"
            v-model.number="acoOptions.numAnts"
            :disabled="isRunning"
          />
        </div>
        <div class="config-item">
          <label for="iters">К-ть ітерацій:</label>
          <input
            type="number"
            id="iters"
            v-model.number="acoOptions.numIterations"
            :disabled="isRunning"
          />
        </div>
        <div class="config-item">
          <label for="alpha">Alpha (α):</label>
          <input
            type="number"
            step="0.1"
            id="alpha"
            v-model.number="acoOptions.alpha"
            :disabled="isRunning"
          />
        </div>
        <div class="config-item">
          <label for="beta">Beta (β):</label>
          <input
            type="number"
            step="0.1"
            id="beta"
            v-model.number="acoOptions.beta"
            :disabled="isRunning"
          />
        </div>
        <div class="config-item">
          <label for="rho">Rho (ρ):</label>
          <input
            type="number"
            step="0.01"
            id="rho"
            v-model.number="acoOptions.rho"
            :disabled="isRunning"
          />
        </div>
      </div>

      <div class="config-box item-editor">
        <h3>Редактор предметів</h3>
        <div class="config-item">
          <label for="capacity">Місткість біна:</label>
          <input
            type="number"
            id="capacity"
            v-model.number="binCapacity"
            :disabled="isRunning"
          />
        </div>

        <form @submit.prevent="addItem" class="add-item-form">
          <label for="newItem">Нова вага:</label>
          <input
            type="number"
            id="newItem"
            v-model.number="newItemWeight"
            :disabled="isRunning"
            min="1"
          />
          <button type="submit" :disabled="isRunning">+</button>
        </form>

        <div class="item-list">
          <span
            v-for="(item, index) in itemsData"
            :key="item.id"
            class="item-tag-editable"
          >
            Вага:
            <input
              type="number"
              v-model.number="item.weight"
              :disabled="isRunning"
              class="item-weight-input"
              min="1"
            />
            <button
              @click="removeItem(index)"
              :disabled="isRunning"
              class="remove-btn"
            >
              ×
            </button>
          </span>
        </div>
      </div>
    </div>
    <div class="info-container">
      <div class="info-box" v-if="greedySolution">
        <h3>Вхідні дані (Запуск)</h3>
        <p>
          <b>Місткість біна: {{ greedySolution.binCapacity }}</b>
        </p>
        <p>Предмети:</p>
        <div>
          <span
            v-for="item in greedySolution.order"
            :key="item.id"
            class="item-tag"
          >
            ID: {{ item.id }} (Вага: {{ item.weight }})
          </span>
        </div>
      </div>
      <div class="info-box" v-if="greedySolution">
        <h3>Рішення "Жадібного" алгоритму</h3>
        <SolutionDisplay :solution="greedySolution" />
      </div>
      <div class="info-box" v-if="!isRunning && finalSolution">
        <h3>Фінальне рішення АСО</h3>
        <SolutionDisplay :solution="finalSolution" />
      </div>
    </div>

    <div class="visual-container">
      <div class="visual">
        <h3>Теплова карта феромонів</h3>
        <canvas ref="pheromoneCanvas" width="400" height="400"></canvas>
      </div>

      <div class="visual">
        <h3>Найкраще знайдене пакування (Global Best)</h3>
        <canvas ref="binsCanvas" width="400" height="400"></canvas>
      </div>

      <div class="visual">
        <h3>Графік збіB</h3>
        <canvas ref="chartCanvas" width="400" height="400"></canvas>
      </div>
    </div>
  </div>
</template>

<script>
import Chart from "chart.js/auto";
import { markRaw } from "vue";
// 1. ІМПОРТУЄМО НОВИЙ КОМПОНЕНТ
import SolutionDisplay from "./components/SolutionDisplay.vue";

// --- Клас MMAS_BinPacking (БЕЗ ЗМІН) ---
// (Він залишається тут)
class MMAS_BinPacking {
  constructor(vueInstance) {
    this.vue = vueInstance;
    this.items = [...vueInstance.itemsData];
    this.numItems = this.items.length;
    this.binCapacity = vueInstance.binCapacity;
    this.options = { ...vueInstance.acoOptions };

    this.heuristics = [];
    this.tauMax = null;
    this.tauMin = null;
  }
  initialize() {
    this.heuristics = Array(this.numItems)
      .fill(0)
      .map(() => Array(this.numItems).fill(0));
    for (let i = 0; i < this.numItems; i++) {
      for (let j = 0; j < this.numItems; j++) {
        if (i !== j) {
          // Використовуємо ID для індексації евристик
          this.heuristics[this.items[i].id] =
            this.heuristics[this.items[i].id] || [];
          this.heuristics[this.items[i].id][this.items[j].id] =
            this.items[j].weight;
        }
      }
    }
    const greedyOrder = [...this.items].sort((a, b) => b.weight - a.weight);
    const greedyResult = this._evaluate(greedyOrder);

    greedyResult.binCapacity = this.binCapacity;

    this.vue.greedySolution = greedyResult;
    this.vue.globalBest = greedyResult;

    this.tauMax = 1.0 / (this.options.rho * greedyResult.bins);
    this.tauMin = this.tauMax / (2.0 * this.numItems);

    // Ініціалізуємо феромони на основі ID
    const maxId = Math.max(...this.items.map((i) => i.id)) + 1;
    const pheromones = Array(maxId)
      .fill(0)
      .map(() => Array(maxId).fill(this.tauMax));
    this.vue.pheromones = pheromones;
  }
  runIteration() {
    let iterationBest = { order: [], bins: Infinity, layout: {} };
    for (let ant = 0; ant < this.options.numAnts; ant++) {
      const order = this._constructSolution();
      const evalResult = this._evaluate(order);
      if (evalResult.bins < iterationBest.bins) {
        iterationBest = { order, ...evalResult };
      }
    }
    if (iterationBest.bins < this.vue.globalBest.bins) {
      iterationBest.binCapacity = this.binCapacity;
      this.vue.globalBest = iterationBest;
    }
    this._updatePheromones();
  }
  _updatePheromones() {
    const pheromones = this.vue.pheromones;
    // 1. Випаровування
    for (let i = 0; i < pheromones.length; i++) {
      if (!pheromones[i]) continue;
      for (let j = 0; j < pheromones[i].length; j++) {
        if (i === j || !pheromones[i][j]) continue;
        pheromones[i][j] *= 1.0 - this.options.rho;
        if (pheromones[i][j] < this.tauMin) {
          pheromones[i][j] = this.tauMin;
        }
      }
    }
    // 2. Додавання
    const depositAmount = 1.0 / this.vue.globalBest.bins;
    const bestOrder = this.vue.globalBest.order;
    for (let k = 0; k < bestOrder.length - 1; k++) {
      const itemI_id = bestOrder[k].id;
      const itemJ_id = bestOrder[k + 1].id;

      pheromones[itemI_id][itemJ_id] += depositAmount;

      if (pheromones[itemI_id][itemJ_id] > this.tauMax) {
        pheromones[itemI_id][itemJ_id] = this.tauMax;
      }
    }
  }
  // ЦЕЙ МЕТОД БУВ ОНОВЛЕНИЙ В ПОПЕРЕДНЬОМУ КРОЦІ
  _constructSolution() {
    const order = [];
    const unvisited = new Set(this.items.map((item) => item.id));
    const unvisitedArray = Array.from(unvisited);
    let currentItemId =
      unvisitedArray[Math.floor(Math.random() * unvisitedArray.length)];

    const firstItem = this.items.find((item) => item.id === currentItemId);
    if (firstItem) {
      order.push(firstItem);
    }
    unvisited.delete(currentItemId);

    const pheromones = this.vue.pheromones;

    while (unvisited.size > 0) {
      let totalProbability = 0;
      const probabilities = [];

      for (const nextItemId of unvisited) {
        if (
          !pheromones[currentItemId] ||
          pheromones[currentItemId][nextItemId] === undefined
        )
          continue;
        // Використовуємо ID для доступу до евристик
        const eta = this.heuristics[currentItemId]?.[nextItemId] || 1.0;
        const tau = Math.pow(
          pheromones[currentItemId][nextItemId],
          this.options.alpha
        );

        const prob = tau * eta;
        probabilities.push({ id: nextItemId, prob: prob });
        totalProbability += prob;
      }

      let nextItemId;
      if (
        totalProbability === 0 ||
        !isFinite(totalProbability) ||
        probabilities.length === 0
      ) {
        nextItemId = Array.from(unvisited)[0];
      } else {
        const r = Math.random() * totalProbability;
        let cumulativeProb = 0;
        for (const p of probabilities) {
          cumulativeProb += p.prob;
          if (r <= cumulativeProb) {
            nextItemId = p.id;
            break;
          }
        }
        if (!nextItemId) {
          nextItemId = probabilities[probabilities.length - 1].id;
        }
      }

      if (nextItemId === undefined) break;

      const nextItem = this.items.find((item) => item.id === nextItemId);
      if (nextItem) {
        order.push(nextItem);
      }

      unvisited.delete(nextItemId);
      currentItemId = nextItemId;
    }
    return order;
  }
  // Метод _evaluate (без змін)
  _evaluate(order) {
    const bins = [];
    for (const item of order) {
      if (!item) continue;
      let placed = false;
      for (let i = 0; i < bins.length; i++) {
        if (bins[i].load + item.weight <= this.binCapacity) {
          bins[i].load += item.weight;
          bins[i].items.push(item);
          placed = true;
          break;
        }
      }
      if (!placed) {
        bins.push({ load: item.weight, items: [item] });
      }
    }
    return { bins: bins.length, layout: bins, order: order };
  }
}

// --- Головний компонент Vue (Оновлений) ---
export default {
  name: "App",
  // 2. РЕЄСТРУЄМО КОМПОНЕНТ
  components: {
    SolutionDisplay,
  },
  data() {
    return {
      acoInstance: null,
      isRunning: false,
      currentIteration: 0,
      statusText: "Готовий до запуску",

      // chartInstance видалено з data()

      itemsData: [
        { id: 0, weight: 8 },
        { id: 1, weight: 7 },
        { id: 2, weight: 6 },
        { id: 3, weight: 6 },
        { id: 4, weight: 5 },
        { id: 5, weight: 4 },
        { id: 6, weight: 4 },
        { id: 7, weight: 3 },
        { id: 8, weight: 2 },
        { id: 9, weight: 2 },
      ],
      binCapacity: 10,
      acoOptions: {
        numAnts: 20,
        numIterations: 200,
        alpha: 1.0,
        beta: 2.0,
        rho: 0.1,
      },
      newItemWeight: 5,
      nextItemId: 10,

      pheromones: [],
      greedySolution: null,
      finalSolution: null,
      globalBest: { bins: Infinity, layout: [], order: [] },
      // chartData видалено з data()
    };
  },

  computed: {
    // ... (без змін)
    statusClass() {
      if (this.isRunning) return "status-working";
      return "status-idle";
    },
  },

  watch: {
    // ... (без змін)
    pheromones: {
      handler() {
        this.drawHeatmap();
      },
      deep: true,
    },
    globalBest: {
      handler(newBest) {
        if (this.chartInstance && this.isRunning) {
          this.chartInstance.data.labels.push(this.currentIteration);
          this.chartInstance.data.datasets[0].data.push(newBest.bins);
          this.chartInstance.update("none");
        }
        this.drawBestBins();
      },
      deep: true,
    },
  },

  methods: {
    // ... (addItem, removeItem, startAlgorithm, runGameLoop, stopAlgorithm - без змін)
    addItem() {
      if (this.newItemWeight > 0 && this.newItemWeight <= this.binCapacity) {
        const newItem = {
          id: this.nextItemId,
          weight: this.newItemWeight,
        };
        this.itemsData.push(newItem);
        this.nextItemId++;
        this.newItemWeight = 5;
      } else if (this.newItemWeight > this.binCapacity) {
        alert("Вага предмета не може бути більшою за місткість біна!");
      }
    },
    removeItem(index) {
      this.itemsData.splice(index, 1);
    },
    startAlgorithm() {
      if (this.itemsData.length === 0) {
        alert("Будь ласка, додайте хоча б один предмет.");
        return;
      }
      const tooHeavy = this.itemsData.find(
        (item) => item.weight > this.binCapacity
      );
      if (tooHeavy) {
        alert(
          `Предмет з вагою ${tooHeavy.weight} не може бути важчим за місткість біна (${this.binCapacity})!`
        );
        return;
      }

      this.resetState();
      this.acoInstance = new MMAS_BinPacking(this);
      this.acoInstance.initialize();
      this.runGameLoop();
    },
    runGameLoop() {
      if (
        !this.isRunning ||
        this.currentIteration >= this.acoOptions.numIterations
      ) {
        this.stopAlgorithm();
        return;
      }
      this.acoInstance.runIteration();
      this.currentIteration++;
      this.statusText = `Працюємо... (Ітерація ${this.currentIteration} / ${this.acoOptions.numIterations})`;
      setTimeout(this.runGameLoop, 50);
    },
    stopAlgorithm() {
      this.isRunning = false;
      this.statusText = `Завершено. Знайдено: ${this.globalBest.bins} бінів.`;
      this.finalSolution = this.globalBest;
    },

    // --- resetState() з виправленням 'markRaw' ---
    resetState() {
      this.isRunning = true;
      this.currentIteration = 0;
      this.statusText = "Ініціалізація...";
      this.greedySolution = null;
      this.finalSolution = null;
      this.globalBest = { bins: Infinity, layout: [], order: [] };
      this.pheromones = [];

      if (this.chartInstance) {
        this.chartInstance.destroy();
      }

      const localChartData = {
        labels: [],
        datasets: [
          {
            label: "К-ть бінів (Global Best)",
            data: [],
            borderColor: "rgba(231, 76, 60, 1)",
            backgroundColor: "rgba(231, 76, 60, 0.1)",
            fill: false,
            tension: 0.1,
          },
        ],
      };

      // ВИКОРИСТОВУЄМО 'markRaw'
      this.chartInstance = markRaw(
        new Chart(this.$refs.chartCanvas.getContext("2d"), {
          type: "line",
          data: localChartData,
          options: {
            scales: { y: { beginAtZero: false, ticks: { stepSize: 1 } } },
            animation: { duration: 0 },
          },
        })
      );

      this.clearCanvas("pheromoneCanvas");
      this.clearCanvas("binsCanvas");
    },

    // --- Методи малювання (Оновлені для роботи з ID) ---
    clearCanvas(canvasRef) {
      const canvas = this.$refs[canvasRef];
      if (canvas) {
        const ctx = canvas.getContext("2d");
        ctx.clearRect(0, 0, canvas.width, canvas.height);
      }
    },

    drawHeatmap() {
      const canvas = this.$refs.pheromoneCanvas;
      if (!canvas || !this.pheromones.length) return;

      const ctx = canvas.getContext("2d");
      const width = canvas.width;

      // Використовуємо itemsData для визначення, ЩО малювати
      const itemsToDraw = this.acoInstance
        ? this.acoInstance.items
        : this.itemsData;
      if (itemsToDraw.length === 0) return;
      const numItems = itemsToDraw.length;

      const cellSize = width / numItems;
      const tauMax = this.acoInstance?.tauMax || 1;
      const tauMin = this.acoInstance?.tauMin || 0;

      for (let i = 0; i < numItems; i++) {
        for (let j = 0; j < numItems; j++) {
          const id_i = itemsToDraw[i].id;
          const id_j = itemsToDraw[j].id;

          if (id_i === id_j) {
            ctx.fillStyle = "#ccc";
          } else {
            const value = this.pheromones[id_i]?.[id_j] || tauMin;
            const normValue = (value - tauMin) / (tauMax - tauMin);
            const hue = 240 * (1 - normValue);
            const lightness = 30 + normValue * 40;
            ctx.fillStyle = `hsl(${hue}, 100%, ${lightness}%)`;
          }
          ctx.fillRect(j * cellSize, i * cellSize, cellSize, cellSize);
        }
      }
    },

    drawBestBins() {
      const canvas = this.$refs.binsCanvas;
      if (!canvas) return;

      const ctx = canvas.getContext("2d");
      const width = canvas.width;
      const height = canvas.height;
      ctx.clearRect(0, 0, width, height);

      const layout = this.globalBest.layout;
      if (!layout || layout.length === 0) return;

      const binCapacity = this.globalBest.binCapacity || this.binCapacity;
      const numBins = layout.length;
      const binWidth = (width - 20) / numBins - 10;
      const binHeight = height - 40;
      const startX = 15;
      const startY = height - 20;

      const colors = {};
      const allItems = this.globalBest.order || [];
      const maxId =
        allItems.length > 0 ? Math.max(...allItems.map((i) => i.id)) + 1 : 1;

      allItems.forEach((item) => {
        if (!colors[item.id]) {
          colors[item.id] = `hsl(${(item.id * 360) / maxId}, 70%, 60%)`;
        }
      });

      for (let i = 0; i < numBins; i++) {
        const bin = layout[i];
        const binX = startX + i * (binWidth + 10);
        ctx.strokeStyle = "#333";
        ctx.strokeRect(binX, startY - binHeight, binWidth, binHeight);

        let currentY = startY;
        if (bin.items) {
          for (const item of bin.items) {
            const itemHeight = (item.weight / binCapacity) * binHeight;
            ctx.fillStyle = colors[item.id] || "#95a5a6";
            ctx.fillRect(
              binX + 2,
              currentY - itemHeight,
              binWidth - 4,
              itemHeight - 2
            );
            ctx.fillStyle = "black";
            ctx.textAlign = "center";
            ctx.fillText(
              item.weight,
              binX + binWidth / 2,
              currentY - itemHeight / 2 + 4
            );
            currentY -= itemHeight;
          }
        }
      }
    },
  },

  mounted() {
    this.nextItemId =
      this.itemsData.length > 0
        ? Math.max(...this.itemsData.map((item) => item.id)) + 1
        : 0;
  },
};
</script>

<style>
/* --- Глобальні стилі --- */
body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background-color: #f4f7f6;
  color: #333;
  margin: 0;
  padding: 20px;
}

#app {
  max-width: 1300px;
  margin: 0 auto;
}

h1,
h3 {
  text-align: center;
  color: #2c3e50;
}

/* --- Панель керування --- */
.controls {
  text-align: center;
  margin-bottom: 20px;
  position: relative;
  height: 60px;
}

#startButton {
  font-size: 1.2em;
  padding: 10px 20px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

#startButton:disabled {
  background-color: #95a5a6;
  cursor: not-allowed;
}

#startButton:hover:not(:disabled) {
  background-color: #2980b9;
}

#statusIndicator {
  font-size: 1.1em;
  margin-top: 10px;
  transition: color 0.3s;
}
.status-idle {
  color: #7f8c8d;
}
.status-working {
  color: #e67e22;
  font-weight: bold;
}

/* --- 
  НОВІ СТИЛІ: Контейнер налаштувань 
--- */
.config-container {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}
.config-box {
  background-color: #fff;
  border: 1px solid #dfe6e9;
  border-radius: 8px;
  padding: 10px 20px;
  width: 400px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}
.config-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}
.config-item label {
  font-weight: 500;
  color: #34495e;
}
.config-item input {
  width: 80px;
  padding: 5px;
  border: 1px solid #bdc3c7;
  border-radius: 4px;
  text-align: right;
}
.config-item input:disabled {
  background-color: #ecf0f1;
}

/* --- Нові стилі: Редактор предметів --- */
.item-editor {
  min-height: 290px; /* Для однакової висоти з блоком параметрів */
}
.add-item-form {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-top: 1px solid #eee;
  margin-top: 10px;
}
.add-item-form label {
  font-weight: 500;
}
.add-item-form input {
  width: 80px;
  padding: 5px;
  border: 1px solid #bdc3c7;
  border-radius: 4px;
}
.add-item-form button {
  font-size: 1.5em;
  font-weight: bold;
  cursor: pointer;
  background-color: #2ecc71;
  color: white;
  border: none;
  border-radius: 4px;
  width: 40px;
  height: 30px;
}
.item-list {
  max-height: 150px;
  overflow-y: auto;
  padding-top: 5px;
}
.item-tag-editable {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #ecf0f1;
  padding: 3px 8px;
  border-radius: 4px;
  margin-bottom: 5px;
  font-family: monospace;
}
.item-weight-input {
  width: 50px;
  border: 1px dashed #7f8c8d;
  background: white;
  text-align: center;
}
.remove-btn {
  font-weight: bold;
  cursor: pointer;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  line-height: 20px;
  padding: 0;
}

/* --- Інформаційні панелі --- */
.info-container {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}
.info-box {
  background-color: #fff;
  border: 1px solid #dfe6e9;
  border-radius: 8px;
  padding: 10px 20px;
  width: 400px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}
.info-box h3 {
  margin-top: 0;
  border-bottom: 2px solid #eee;
  padding-bottom: 5px;
}
.item-tag {
  display: inline-block;
  background-color: #ecf0f1;
  color: #34495e;
  padding: 3px 8px;
  border-radius: 4px;
  margin: 2px;
  font-family: monospace;
}
.info-box p {
  margin: 5px 0;
  line-height: 1.5;
}

/* --- Панелі візуалізації --- */
.visual-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}
.visual {
  background-color: #ffffff;
  border: 1px solid #dfe6e9;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  padding: 15px;
}
canvas {
  display: block;
  margin: 0 auto;
  background-color: #fafafa;
  border: 1px solid #eee;
}
</style>
