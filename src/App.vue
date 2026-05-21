<template>
  <div id="app">
    <header class="student-info">
      <p class="student-name">Ge Valent Nikolas</p>
      <p class="student-nim">NIM: 054128848</p>
    </header>
    <h1>🌤️ Prakiraan Cuaca Jakarta (per Jam)</h1>

    <div v-if="loading" class="loading">
      ⏳ Sedang memuat data cuaca...
    </div>

    <div v-else-if="error" class="error">
      ❌ Error: {{ error }}
    </div>

    <div v-else class="table-container">
      <table>
        <thead>
          <tr>
            <th>time</th>
            <th>temperature_2m</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(suhu, index) in displayedTemperatures" :key="index">
            <td>{{ formatTime(displayedTimes[index]) }}</td>
            <td :class="{ 'hot': suhu > 30, 'cold': suhu < 25 }">
              {{ suhu }} °C
            </td>
          </tr>
        </tbody>
      </table>

      <div class="info">
        <p>📊 Menampilkan {{ displayedCount }} dari {{ totalData }} data</p>
        <button @click="showAllData" v-if="!showingAll">Tampilkan Semua Data</button>
        <button @click="showTenData" v-else>Tampilkan 10 Data Pertama</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      dataCuaca: null,
      loading: true,
      error: null,
      showingAll: false
    }
  },
  computed: {
    totalData() {
      return this.dataCuaca?.hourly?.time?.length || 0
    },
    displayedTimes() {
      if (!this.dataCuaca) return []
      const times = this.dataCuaca.hourly.time
      return this.showingAll ? times : times.slice(0, 10)
    },
    displayedTemperatures() {
      if (!this.dataCuaca) return []
      const temps = this.dataCuaca.hourly.temperature_2m
      return this.showingAll ? temps : temps.slice(0, 10)
    },
    displayedCount() {
      return this.displayedTimes.length
    }
  },
  mounted() {
    this.fetchDataCuaca()
  },
  methods: {
    async fetchDataCuaca() {
      this.loading = true
      this.error = null

      try {
        const url = 'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
        const response = await fetch(url)

        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }

        const data = await response.json()
        this.dataCuaca = data
        console.log('Data cuaca berhasil diambil:', data)
      } catch (err) {
        this.error = err.message
        console.error('Gagal mengambil data cuaca:', err)
      } finally {
        this.loading = false
      }
    },
    formatTime(timeString) {
      if (!timeString) return '-'
      return new Date(timeString).toLocaleString('id-ID', {
        day: 'numeric',
        month: 'short',
        hour: '2-digit',
        minute: '2-digit',
        hour12: false,
      })
    },
    showAllData() {
      this.showingAll = true
    },
    showTenData() {
      this.showingAll = false
    }
  }
}
</script>

<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
  }

  #app {
    max-width: 800px;
    margin: 0 auto;
    background: white;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    overflow: hidden;
  }

  .student-info {
    background: #1a252f;
    color: #ecf0f1;
    padding: 14px 25px;
    text-align: center;
    border-bottom: 1px solid #34495e;
  }

  .student-name {
    font-size: 1.1rem;
    font-weight: 600;
  }

  .student-nim {
    font-size: 0.9rem;
    color: #bdc3c7;
    margin-top: 4px;
  }

  h1 {
    background: #2c3e50;
    color: white;
    padding: 25px;
    text-align: center;
    font-size: 1.8rem;
  }

  .table-container {
    padding: 20px;
    overflow-x: auto;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 1rem;
  }

  thead tr {
    background: #3498db;
    color: white;
  }

  th, td {
    padding: 12px 15px;
    text-align: center;
    border-bottom: 1px solid #ddd;
  }

  tbody tr:hover {
    background: #f5f5f5;
  }

  td.hot {
    color: #e74c3c;
    font-weight: bold;
  }

  td.cold {
    color: #2980b9;
    font-weight: bold;
  }

  .loading, .error {
    padding: 40px;
    text-align: center;
    font-size: 1.2rem;
  }

  .loading {
    color: #3498db;
  }

  .error {
    color: #e74c3c;
  }

  .info {
    margin-top: 20px;
    padding: 15px;
    background: #ecf0f1;
    border-radius: 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
  }

  button {
    background: #3498db;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 0.9rem;
    transition: background 0.3s;
  }

    button:hover {
      background: #2980b9;
    }
</style>