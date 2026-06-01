<template>
  <ion-page>
    <ion-content :fullscreen="true" class="bg">

      <div class="phone-frame">

        <ion-button expand="block" class="refresh-btn" @click="getCrypto">
          Refresh
        </ion-button>

        <div class="crypto-list">
          <div
            class="crypto-card"
            v-for="coin in crypto"
            :key="coin.id"
          >
            <div class="left">
              <small>Rank</small>
              <h1>{{ coin.rank }}</h1>
            </div>

            <div class="middle">
              <small>{{ coin.name }}</small>
              <h2>{{ coin.symbol }}</h2>
            </div>

            <div class="right">
              <small>USD</small>
              <h3>{{ parseFloat(coin.price_usd).toFixed(2) }}</h3>
            </div>
          </div>
        </div>

      </div>

    </ion-content>
  </ion-page>
</template>

<script setup>
import {
  IonPage,
  IonContent,
  IonButton
} from '@ionic/vue'

import { ref, onMounted } from 'vue'
import axios from 'axios'

const crypto = ref([])

const getCrypto = async () => {
  try {
    const response = await axios.get(
      'https://api.coinlore.net/api/tickers/'
    )
    crypto.value = response.data.data
  } catch (error) {
    console.error(error)
  }
}

onMounted(() => {
  getCrypto()
})
</script>

<style scoped>
.bg {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  --background: #dddddd;
}

.phone-frame {
  width: 100%;
  max-width: 400px; 
  height: 100vh;
  padding: 15px;
  background: #f5f5f5;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

@media (min-width: 401px) {
  .phone-frame {
    height: 90vh;
    border-radius: 20px;
    border: 4px solid #333;
  }
}

.refresh-btn {
  position: sticky;
  top: 0;
  z-index: 10;
  margin-bottom: 15px;
}

.crypto-list {
  flex: 1;
  overflow-y: auto;
  padding-right: 4px;
}

.crypto-list::-webkit-scrollbar {
  width: 6px;
}

.crypto-list::-webkit-scrollbar-thumb {
  background: #999;
  border-radius: 10px;
}

.crypto-card {
  display: grid;
  grid-template-columns: 60px 1fr 120px; 
  align-items: center;
  background: #f3e7b2;
  border: 1px solid #d8c36e;
  padding: 12px;
  margin-bottom: 4px;
}

.left h1,
.middle h2,
.right h3 {
  margin: 0;
  font-size: 24px;
  font-weight: bold;
}

small {
  font-size: 12px;
  color: #333;
}
</style>