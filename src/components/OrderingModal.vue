<template>
  <Teleport to="body">
    <div v-if="isOpen" class="ue-modal-overlay">
      <div class="ue-modal-container">
        <header class="modal-header">
          <button v-if="stack.length > 1" @click="goBack" class="back-btn">←</button>
          <button v-else @click="close" class="close-btn">✕</button>
          <h2>{{ currentView.title }}</h2>
        </header>

        <main class="modal-body">
          <div v-for="option in currentView.options" :key="option.id" 
               class="option-item" @click="handleSelect(option)">
            <div class="option-info">
              <span class="name">{{ option.name }}</span>
              <span v-if="option.price" class="price">+${{ option.price }}</span>
            </div>
            <span v-if="option.subOptions" class="arrow">❯</span>
            <input v-else type="radio" :name="currentView.id" />
          </div>
        </main>

        <footer class="modal-footer">
          <button @click="confirmSelection" class="submit-btn">
            {{ stack.length > 1 ? '確認返回' : '加入購物車' }}
          </button>
        </footer>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { ref, computed } from 'vue';

// Expose isOpen so parent can control it, or just use it internally? 
// The user's code has `const isOpen = ref(false);` but doesn't expose it via defineExpose or props.
// However, the user provided code has logic `const close = () => { isOpen.value = false; ... }`.
// Ideally, this should be controlled by a prop or expose a method to open.
// To make it functional as a demo, I will expose `open` method or allow `isOpen` to be changed.
// Actually, looking at the code, `isOpen` is local state. There is no way to open it initially!
// I should probably add `defineExpose({ open })` or similar to make it usable from App.vue.
// Or just change `isOpen` to `true` initially for the demo?
// Better: add an `open` method and expose it.

const isOpen = ref(false);

const open = () => {
  isOpen.value = true;
};

// 模擬動態資料結構：每個選項都可能有 subOptions
const productData = {
  id: 'main-item',
  title: '經典厚牛肉堡',
  options: [
    { id: 'opt-1', name: '不加洋蔥', price: 0 },
    { 
      id: 'opt-2', 
      name: '升級豪華套餐', 
      price: 80,
      subOptions: {
        id: 'sub-1',
        title: '選擇套餐配餐',
        options: [
          { id: 's-1', name: '大薯', price: 0 },
          { 
            id: 's-2', 
            name: '特選咖啡', 
            price: 20,
            subOptions: {
              id: 'sub-2',
              title: '咖啡客製化',
              options: [
                { id: 'c-1', name: '加肉桂粉', price: 5 },
                { id: 'c-2', name: '加焦糖', price: 10 }
              ]
            }
          }
        ]
      }
    }
  ]
};

// 堆疊管理：初始化時放入主商品資訊
const stack = ref([productData]);

// 計算屬性：永遠顯示堆疊的最上層
const currentView = computed(() => stack.value[stack.value.length - 1]);

// 選擇邏輯
const handleSelect = (option) => {
  if (option.subOptions) {
    // 如果有子選項，將其「推入」堆疊，畫面會自動更新
    stack.value.push(option.subOptions);
  } else {
    // 處理單純的選取邏輯 (如 radio check)
    // Here we might want to actually select it visually
    console.log('Selected:', option.name);
  }
};

// 返回上一層
const goBack = () => {
  if (stack.value.length > 1) {
    stack.value.pop();
  }
};

const close = () => {
  isOpen.value = false;
  stack.value = [productData]; // 重置
};

const confirmSelection = () => {
    // In real app, this would collect selection.
    // For demo, just go back or close.
    // Logic from user code:
    // {{ stack.length > 1 ? '確認返回' : '加入購物車' }}
    if (stack.value.length > 1) {
        goBack();
    } else {
        alert('已加入購物車!');
        close();
    }
}

defineExpose({
    open
});
</script>

<style scoped>
/* 仿 Uber Eats 樣式 */
.ue-modal-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: rgba(0,0,0,0.6); display: flex; align-items: flex-end;
  z-index: 9999;
}
.ue-modal-container {
  background: white; width: 100%; max-height: 90vh;
  border-radius: 12px 12px 0 0; display: flex; flex-direction: column;
  animation: slide-up 0.3s ease-out;
  color: #333;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}
.modal-header { padding: 16px; display: flex; align-items: center; justify-content: center; position: relative; border-bottom: 1px solid #eee; }
.back-btn, .close-btn {
  position: absolute; left: 16px; background: none; border: none; font-size: 20px; cursor: pointer; padding: 4px;
}
.modal-header h2 {
    font-size: 16px; font-weight: 600; margin: 0;
}

.modal-body {
    overflow-y: auto;
    flex: 1;
}

.option-item {
  padding: 16px; display: flex; justify-content: space-between; align-items: center;
  border-bottom: 1px solid #f6f6f6; cursor: pointer;
  transition: background 0.2s;
}
.option-item:active {
    background: #f0f0f0;
}

.option-info {
    display: flex; flex-direction: column;
}

.name { font-size: 16px; }
.price { font-size: 14px; color: #666; margin-top: 4px; }
.arrow { color: #ccc; }

.modal-footer {
    padding: 16px; border-top: 1px solid #eee;
}

.submit-btn {
  background: black; color: white; width: 100%; padding: 16px; border: none; font-size: 16px; font-weight: 600; border-radius: 4px; cursor: pointer;
}

@keyframes slide-up {
    from { transform: translateY(100%); }
    to { transform: translateY(0); }
}
</style>
