<template>
  <Teleport to="body">
    <!-- 
      根層級 (depth 0) 使用 slide-up 動畫，子層級 (depth > 0) 使用 slide-left (從右邊滑入) 
    -->
    <Transition :name="depth > 0 ? 'slide-left' : 'slide-up'" appear>
      <div v-if="isOpen" class="rm-overlay" :style="{ zIndex: 1000 + depth * 10 }">
        
        <!-- 點擊遮罩關閉 (僅在非滿版時有效，滿版時通常不需要點擊背景關閉) -->
        <div v-if="depth === 0" class="rm-backdrop" @click="closeSelf"></div>


        <!-- 
        主要容器：加上 transition class 
        當有子層級打開 (isSubOpen) 時，這層會有 "pushed-back" 的效果 (縮小 + 變暗)
        -->
        <div class="rm-container" :class="{ 'pushed-back': isSubOpen }">
          <div class="rm-content">
            <header class="rm-header">
              <button @click="closeSelf" class="nav-btn">
                <!-- 左上角按鈕：第一層顯示 X，內層顯示 ← -->
                <span class="icon">{{ depth > 0 ? '←' : '✕' }}</span>
              </button>
              <h3 class="title">{{ title }}</h3>
              <!-- 右側顯示 Step 資訊 -->
              <div class="step-indicator">Step {{ depth + 1 }}</div>
            </header>
            
            <div class="rm-body">
              <div 
                v-for="option in options" 
                :key="option.id" 
                class="rm-option"
                @click="handleSelect(option)"
              >
                <div class="opt-left">
                  <span class="opt-name">{{ option.name }}</span>
                  <span v-if="option.price > 0 && option.type === 'toggle'" class="opt-price">+${{ option.price }}</span>
                  <span v-if="option.price > 0 && option.type === 'nav'" class="opt-price">+${{ option.price }}</span>
                </div>
                
                <div class="opt-right">
                   <!-- Nav type: Show CUSTOMIZE > -->
                   <div v-if="option.type === 'nav'" class="nav-hint">
                      <span class="customize-text">CUSTOMIZE</span>
                      <span class="arrow">❯</span>
                   </div>

                   <!-- Toggle type: Show Checkbox/Radio -->
                   <div v-else class="check-circle" :class="{ checked: isSelected(option.id) }">
                      <!-- Simple inner circle for radio effect -->
                      <div class="inner-circle"></div>
                   </div>
                </div>
              </div>
            </div>

            <footer class="rm-footer">
              <button class="action-btn" @click="confirm">
                 <span class="btn-text">
                   {{ depth > 0 ? 'Save' : 'Add to cart' }}
                 </span>
                 <span class="btn-price">
                   ${{ currentTotal }}
                 </span>
              </button>
              <div class="footer-note">Prices are inclusive of all taxes</div>
            </footer>
          </div>
          <!-- 遮罩層：當 pushed-back 時顯示，避免使用者點擊到已經推後的層級 -->
          <div v-if="isSubOpen" class="interaction-lock"></div>
        </div>

        <!-- 遞迴呼叫自己：如果當前這層有選中含有 subOptions 的項目，就渲染下一層 -->
        <!-- 我們不透過 stack 陣列管理，而是直接結構化遞迴 -->
        <RecursiveModal
          v-if="activeSubData"
          :is-open="isSubOpen"
          :title="activeSubData.title"
          :options="activeSubData.options"
          :base-price="activeSubData.basePrice || 0"
          :depth="depth + 1"
          @close="closeSubModal"
          @confirm="handleSubConfirm"
        />

      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, watch, computed } from 'vue'; // Added computed

// 遞迴元件需要宣告自己的名稱 (Vue 3 SFC 自動推斷，但在某些遞迴情境顯式 import 自己是常見做法，不過 setup 語法糖下可以直接用)
// 為了確保遞迴調用順利，通常元件名稱會自動解析為檔名，我們這裡就依賴檔名 RecursiveModal.vue

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false
  },
  title: {
    type: String,
    default: ''
  },
  options: {
    type: Array,
    default: () => []
  },
  basePrice: {
    type: Number,
    default: 0
  },
  depth: {
    type: Number,
    default: 0
  }
});

const emit = defineEmits(['close', 'confirm']);

// 當前這層選中了哪個子資料 (Navigation)
const activeSubData = ref(null);
const isSubOpen = ref(false);

// 當前這層選中了哪些 Toggle 選項
const selectedIds = ref(new Set());

// 計算當前總價格 (僅為視覺展示，包含 base + selected toggles)
// 注意：這裡只計算當前層級的 toggle 價格，如果要包含 "upgrade" 的價格，通常需要更複雜的狀態管理
// 這裡簡單實作：basePrice + sum of selected toggles
const currentTotal = computed(() => {
    let total = props.basePrice;
    props.options.forEach(opt => {
        if (opt.type === 'toggle' && selectedIds.value.has(opt.id)) {
            total += opt.price;
        }
    });
    return total;
});

const isSelected = (id) => selectedIds.value.has(id);

const handleSelect = (option) => {
  if (option.type === 'nav' && option.subOptions) {
    // Navigation logic
    activeSubData.value = option.subOptions;
    isSubOpen.value = true;
  } else if (option.type === 'toggle') {
     // Toggle logic
     const newSet = new Set(selectedIds.value);
     if (newSet.has(option.id)) {
         newSet.delete(option.id);
     } else {
         newSet.add(option.id);
     }
     selectedIds.value = newSet;
  }
};

const closeSelf = () => {
  emit('close');
};

const closeSubModal = () => {
  isSubOpen.value = false;
  // 延遲清空資料讓動畫跑完（可選）
  setTimeout(() => {
    activeSubData.value = null;
  }, 300);
};

const handleSubConfirm = () => {
    // 子層確認後，通常是關閉子層，回到這層
    closeSubModal();
}

const confirm = () => {
    emit('confirm');
}
</script>

<style scoped>
.rm-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  display: flex; align-items: flex-end;
  pointer-events: none; 
}

.rm-overlay > * {
    pointer-events: auto;
}

.rm-backdrop {
    position: absolute; top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.5); /* Darker backdrop */
    transition: opacity 0.3s;
}

/* 
  這層是用來確保當 rm-container 縮小時，背後是黑色的。
  避免因 body 是白色而看不出縮小效果。
*/
.transition-bg {
    position: absolute; top: 0; left: 0; width: 100%; height: 100%;
    background: #000;
    z-index: -1; 
}

.rm-container {
  background: white; 
  width: 100%; 
  height: 100%; 
  display: flex; flex-direction: column;
  position: relative;
  box-shadow: -10px 0 30px rgba(0,0,0,0.2); 
  
  /* Transition for push-back effect */
  will-change: transform, filter, border-radius;
  transition: transform 0.4s cubic-bezier(0.32, 0.72, 0, 1), 
              border-radius 0.4s cubic-bezier(0.32, 0.72, 0, 1),
              filter 0.4s cubic-bezier(0.32, 0.72, 0, 1);
  transform-origin: center top; /* Scale from top to simulate stack */
}

/* 
  Pushed Back State 
  When a child modal opens, this parent modal scales down slightly and dims.
*/
.pushed-back {
    transform: scale(0.92) translateY(12px); /* Slightly more scale for visibility */
    border-radius: 16px 16px 0 0; 
    filter: brightness(0.7); 
    overflow: hidden; 
}

/* Use a wrapper for content logic layout */
.rm-content {
    display: flex; flex-direction: column; height: 100%; width: 100%;
}

.interaction-lock {
    position: absolute; top: 0; left: 0; width: 100%; height: 100%;
    z-index: 10; /* Block interaction */
}

.rm-header {
    height: 56px;
    padding: 0 16px; 
    border-bottom: 1px solid #eee; 
    display: flex; 
    align-items: center; 
    justify-content: space-between;
    background: white;
    flex-shrink: 0;
}

.nav-btn {
    background: none; border: none; 
    width: 40px; height: 40px; 
    display: flex; align-items: center; justify-content: flex-start;
    cursor: pointer; padding: 0;
}

.nav-btn .icon {
    font-size: 24px; color: #333;
}

.title {
    font-size: 18px; font-weight: 700; margin: 0;
    color: #000;
}

.step-indicator {
    font-size: 14px; color: #666; font-weight: 500;
}

.rm-body { flex: 1; overflow-y: auto; background: #fff; }

.rm-option {
    padding: 16px; border-bottom: 1px solid #f2f2f2; 
    display: flex; justify-content: space-between; align-items: center;
    cursor: pointer;
    min-height: 64px; /* Slightly taller row */
}

.opt-left { display: flex; flex-direction: column; }
.opt-name { font-size: 16px; font-weight: 500; color: #000; margin-bottom: 4px; }
.opt-price { font-size: 14px; color: #666; }

.opt-right { display: flex; align-items: center; }

/* Navigation Hint Styles */
.nav-hint { display: flex; align-items: center; gap: 4px; }
.customize-text { font-size: 12px; font-weight: 700; color: #999; letter-spacing: 0.5px; }
.arrow { color: #999; font-size: 12px; }

/* Radio/Checkbox Styles */
.check-circle {
    width: 24px; height: 24px;
    border: 2px solid #ddd;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.2s;
}

.check-circle.checked {
    border-color: #000;
    background: #000; /* Or just border, let's imitate the image which usually has a dot or fill */
}

.inner-circle {
    width: 10px; height: 10px;
    background: white;
    border-radius: 50%;
    opacity: 0;
    transform: scale(0);
    transition: all 0.2s;
}

.check-circle.checked .inner-circle {
    opacity: 1;
    transform: scale(1);
}

.rm-footer { 
    padding: 16px; border-top: 1px solid #f0f0f0; background: white; 
    padding-bottom: max(16px, env(safe-area-inset-bottom)); 
}
.action-btn {
    width: 100%; background: #000; color: white; padding: 16px; border: none; border-radius: 8px; font-size: 16px; font-weight: 600;
    display: flex; justify-content: space-between; align-items: center;
}
.footer-note {
    text-align: center; color: #999; font-size: 12px; margin-top: 12px;
}

/* --- Animations --- */

/* Slide Up (for Root) */
.slide-up-enter-active,
.slide-up-leave-active {
  transition: transform 0.4s cubic-bezier(0.32, 0.72, 0, 1);
}
.slide-up-enter-from,
.slide-up-leave-to {
  transform: translateY(100%);
}

/* Slide Left (for Nested) - More prominent ease */
.slide-left-enter-active,
.slide-left-leave-active {
  transition: transform 0.4s cubic-bezier(0.32, 0.72, 0, 1); /* Standard iOS-like ease */
}
.slide-left-enter-from,
.slide-left-leave-to {
  transform: translateX(100%);
}
</style>
