<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Crypto Data Ticker</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <ion-list>
        <ion-item v-for="coin in coins" :key="coin.id">
          <ion-grid>
            <ion-row class="ion-align-items-center">
              <ion-col size="2">
                <ion-badge color="primary">{{ coin.rank }}</ion-badge>
              </ion-col>
              <ion-col size="6">
                <ion-label>
                  <h2>{{ coin.name }}</h2>
                  <p>{{ coin.symbol }}</p>
                </ion-label>
              </ion-col>
              <ion-col size="4" class="ion-text-end">
                <ion-label color="success"> ${{ coin.price_usd }} </ion-label>
              </ion-col>
            </ion-row>
          </ion-grid>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
  IonGrid,
  IonRow,
  IonCol,
  IonBadge,
} from "@ionic/vue";

interface Coin {
  id: string;
  symbol: string;
  name: string;
  nameid: string;
  rank: number;
  price_usd: string;
}

const coins = ref<Coin[]>([]);

onMounted(async () => {
  try {
    const res = await fetch("https://api.coinlore.net/api/tickers/");
    const data = await res.json();
    coins.value = data.data;
  } catch (error) {
    console.error("Error fetching crypto data:", error);
  }
});
</script>
