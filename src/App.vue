<script setup>
import { ref } from 'vue'
import OrderingModal from './components/OrderingModal.vue'
import RecursiveModal from './components/RecursiveModal.vue'

// --- Demo Data ---
// --- Demo Data ---
const productData = {
  id: 'main-item',
  title: 'Classic Thick Beef Burger',
  basePrice: 120,
  options: [
    { id: 'opt-1', name: 'No Onions', price: 0, type: 'toggle' },
    { id: 'opt-2', name: 'Extra Cheese', price: 15, type: 'toggle' },
    { 
      id: 'opt-3', 
      name: 'Upgrade to Deluxe Meal', 
      price: 80, 
      type: 'nav',
      subOptions: {
        title: 'Choose a Side',
        basePrice: 0,
        options: [
          { id: 's-1', name: 'French Fries', price: 0, type: 'toggle' },
          { id: 's-2', name: 'Onion Rings', price: 10, type: 'toggle' },
          { 
            id: 's-3', 
            name: 'Caesar Salad', 
            price: 5, 
            type: 'nav',
            subOptions: {
               title: 'Salad Dressing',
               basePrice: 0,
               options: [
                 { id: 'd-1', name: 'Caesar', price: 0, type: 'toggle' },
                 { id: 'd-2', name: 'Vinaigrette', price: 0, type: 'toggle' }
               ]
            }
          }
        ]
      }
    },
    {
      id: 'opt-4',
      name: 'Add a Soft Drink',
      price: 35,
      type: 'nav',
      subOptions: {
        title: 'Select Drink',
        basePrice: 0,
        options: [
            { id: 'dr-1', name: 'Coke', price: 0, type: 'toggle' },
            { id: 'dr-2', name: 'Sprite', price: 0, type: 'toggle' },
            { id: 'dr-3', name: 'Iced Tea', price: 5, type: 'toggle' }
        ]
      }
    }
  ]
};

// --- Ref Controls ---
const modalRef = ref(null)
const isRecursiveOpen = ref(false)

const openStackModal = () => {
    modalRef.value?.open()
}

const openRecursiveModal = () => {
    isRecursiveOpen.value = true
}

const onRecursiveClose = () => {
    isRecursiveOpen.value = false
}
</script>

<template>
  <div class="app-container">
    <h1>Vue 3 Modal Patterns</h1>
    
    <!-- <div class="demo-section">
      <h3>Pattern 1: Stack Management (One Component)</h3>
      <p>單一元件負責渲染當前層級，透過陣列管理歷程。</p>
      <button @click="openStackModal" class="demo-btn">開啟 Stack Modal</button>
    </div> -->

    <div class="divider"></div>

    <div class="demo-section">
      <h3>Pattern 2: Recursive Components (Nested Modals)</h3>
      <p>元件遞迴呼叫自己，產生真實的 DOM 堆疊。</p>
      <button @click="openRecursiveModal" class="demo-btn alt">開啟 Recursive Modal</button>
    </div>
    
    <!-- Pattern 1 Component -->
    <OrderingModal ref="modalRef" />

    <!-- Pattern 2 Component -->
    <!-- 注意：這裡我們直接傳入最上層的資料 -->
    <RecursiveModal
      :is-open="isRecursiveOpen"
      :title="productData.title"
      :options="productData.options"
      @close="onRecursiveClose"
      @confirm="onRecursiveClose"
    />
  </div>
</template>

<style scoped>
.app-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    font-family: sans-serif;
    color: #333;
    max-width: 600px;
    margin: 0 auto;
    text-align: center;
}

.demo-section {
    margin: 20px 0;
}

.divider {
    width: 80%;
    height: 1px;
    background: #ddd;
    margin: 20px 0;
}

.demo-btn {
    padding: 12px 24px;
    font-size: 16px;
    background-color: #06c167;
    color: white;
    border: none;
    border-radius: 30px;
    cursor: pointer;
    transition: transform 0.2s;
}

.demo-btn.alt {
    background-color: #2c3e50;
}

.demo-btn:hover {
    filter: brightness(1.1);
    transform: scale(1.05);
}

.demo-btn:active {
    transform: scale(0.95);
}
</style>
