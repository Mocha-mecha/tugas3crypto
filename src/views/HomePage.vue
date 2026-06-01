<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Crypto Ticker</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <!-- Tombol Refresh -->
      <div class="ion-text-center ion-margin-bottom">
        <ion-button @click="fetchData" color="primary">
          <ion-icon :icon="refreshOutline" slot="start"></ion-icon>
          Refresh
        </ion-button>
      </div>

      <!-- Loading indicator -->
      <div v-if="loading" class="ion-text-center">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Memuat data...</p>
      </div>

      <!-- Error message -->
      <div v-else-if="error" class="ion-text-center ion-padding">
        <ion-icon :icon="alertCircleOutline" color="danger" style="font-size: 48px;"></ion-icon>
        <p color="danger">{{ error }}</p>
      </div>

      <!-- Daftar Crypto -->
      <ion-list v-else>
        <ion-item
          v-for="coin in coins"
          :key="coin.id"
          lines="full"
          class="crypto-item"
        >
          <!-- Rank -->
          <div class="rank-box" slot="start">
            <span class="rank-label">Rank</span>
            <span class="rank-number">{{ coin.rank }}</span>
          </div>

          <!-- Nama & Symbol -->
          <ion-label>
            <p class="coin-name">{{ coin.name }}</p>
            <h2 class="coin-symbol">{{ coin.symbol }}</h2>
          </ion-label>

          <!-- Harga -->
          <div class="price-box" slot="end">
            <span class="price-label">USD</span>
            <span class="price-value">{{ formatPrice(coin.price_usd) }}</span>
          </div>
        </ion-item>
      </ion-list>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import {
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
  IonList, IonItem, IonLabel, IonButton, IonIcon,
  IonSpinner
} from '@ionic/vue';
import { refreshOutline, alertCircleOutline } from 'ionicons/icons';

// Tipe data coin
interface Coin {
  id: string;
  rank: string;
  name: string;
  symbol: string;
  price_usd: string;
}

// State
const coins = ref<Coin[]>([]);
const loading = ref(false);
const error = ref('');

// Fungsi ambil data dari API
const fetchData = async () => {
  loading.value = true;
  error.value = '';
  try {
    const response = await fetch('https://api.coinlore.net/api/tickers/');
    if (!response.ok) throw new Error('Gagal mengambil data');
    const json = await response.json();
    coins.value = json.data;
  } catch (err: any) {
    error.value = err.message || 'Terjadi kesalahan';
  } finally {
    loading.value = false;
  }
};

// Format harga: tampilkan 2 desimal, kecuali harga sangat kecil
const formatPrice = (price: string): string => {
  const num = parseFloat(price);
  if (num >= 1) return num.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
  return num.toFixed(6);
};

// Otomatis fetch saat halaman dibuka
onMounted(() => {
  fetchData();
});
</script>

<style scoped>
.crypto-item {
  --padding-top: 12px;
  --padding-bottom: 12px;
  --background: #fffbeb;
}

.rank-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 48px;
  margin-right: 12px;
}

.rank-label {
  font-size: 10px;
  color: #888;
  text-transform: uppercase;
}

.rank-number {
  font-size: 22px;
  font-weight: 700;
  color: #333;
  line-height: 1;
}

.coin-name {
  font-size: 12px;
  color: #555;
  margin: 0;
}

.coin-symbol {
  font-size: 22px;
  font-weight: 700;
  color: #222;
  margin: 0;
}

.price-box {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.price-label {
  font-size: 10px;
  color: #888;
  text-transform: uppercase;
}

.price-value {
  font-size: 16px;
  font-weight: 600;
  color: #222;
}
</style>