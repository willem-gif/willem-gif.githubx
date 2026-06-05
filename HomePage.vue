<template>
  <ion-content>
    <div class="container">

      <h1 class="title">Crypto Market</h1>

      <button class="refresh-btn" @click="fetchData">
        <ion-spinner
        v-if="loading"
        name="crescent">
      </ion-spinner>

      <span v-else> Refresh Data</span>
      </button>

      <div v-if="loading" class="loading-text">
        Loading Data Crypto...
      </div>

      <div v-else>

        <div
        class="crypto-card"
        v-for="coin in coins"
        :key="coin.id">
      
      <div class="left">
        <p class="rank-title">Rank</p>
        <p class="rank-number">
          #{{ coin.rank }}
        </p>
      </div>

      <div class="middle">
        <p class="name">{{ coin.name }}</p>
        <p class="symbol">{{ coin.symbol }}</p>
      </div>

      <div class="right">
        <p class="currency">USD</p>
        <p class="price">
          ${{ Number(coin.price_usd).toLocaleString() }}
        </p>
      </div>

    </div>
      
  </div>
    
</div>
</ion-content>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { IonContent, IonSpinner } from '@ionic/vue';

const coins = ref([]);
const loading = ref(true);

async function fetchData() {
  loading.value = true;

  const url = "https://api.coinlore.net/api/tickers/";

  try {
    const response = await fetch(url);
    const data = await response.json();

    coins.value = data.data.slice(0, 7);

  } catch (error) {
    console.error("Erorr fetching:", error);
  }
  
  loading.value = false;
}

onMounted(() => {
  fetchData();
});
</script>

<style>
.container {
  max-width: 450px;
  margin: 20px auto;
  padding: 15px;
}

.title {
  text-align: center;
  margin-bottom: 20px;
  font-size: 28px;
  font-weight: bold;
}

.refresh-btn {
  width: 100%;
  padding: 12px;
  background: #1c67ff;
  border: none;
  color: white;
  border-radius: 12px;
  font-size: 18px;
  cursor: pointer;
  margin-bottom: 20px;
  display: flex;
  justify-content: center;
  gap: 8px;
  transition: 0.3s;
}

.refresh-btn:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}

.loading-text {
  text-align: center;
  font-size: 20px;
  padding: 20px;
}

.crypto-card {
  background: #ffffff;
  border: 1px solid #e5e5e5;
  border-radius: 14px;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0,);
  transition: 0.3s;
}

.crypto-card:hover {
  transform: scale(1.02);
}

.left,
.middle,
.right {
  flex: 1;
}

.rank-title {
  font-size: 12px;
  color: #888;
}

.rank-number {
  font-size: 20px;
  font-weight: bold;
  color: #000;
}

.name {
  font-size: 16px;
  font-weight: bold;
  color: #222;
}

.symbol {
  font-size: 14px;
  color: #666;
}

.currency {
  font-size: 12px;
  text-align: right;
  color: #777;
}

.price {
  font-size: 18px;
  font-weight: bold;
  text-align: right;
  color: #1c67ff;
}
</style>