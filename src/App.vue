<script setup lang="ts">
import { ref } from 'vue';
import { 
  Leaf, Heart, Wind, LineChart, Frown, Moon, Home, Activity, 
  Bot, User, ChevronRight, Sparkles, Droplet, Smile, TestTube, 
  Thermometer, ArrowLeft, Send, Info 
} from 'lucide-vue-next';
import NavItem from './components/NavItem.vue';

const activeTab = ref('home');
</script>

<template>
  <div class="flex items-center justify-center min-h-screen bg-gray-200 sm:p-8 font-sans text-gray-800">
    <!-- iPhone 17 Pro Frame -->
    <div class="relative w-full max-w-[393px] h-[100dvh] sm:h-[852px] bg-[#FEF9E6] sm:rounded-[50px] sm:shadow-[0_0_0_12px_#1a1a1a,0_0_0_14px_#e5e5e5,0_25px_50px_-12px_rgba(0,0,0,0.5)] overflow-hidden flex flex-col">
      
      <!-- Dynamic Island (Desktop only) -->
      <div class="absolute top-0 inset-x-0 pointer-events-none hidden sm:flex justify-center items-start pt-3 z-50">
        <div class="w-[120px] h-[36px] bg-black rounded-full"></div>
      </div>

      <div 
        v-if="activeTab === 'du'"
        class="absolute inset-0 z-40 flex flex-col"
        :style="{
          background: 'linear-gradient(135deg, #FDFBF4 0%, #F8F4EA 50%, #F2EBE0 100%)'
        }"
      >
        <!-- Header -->
        <div class="flex items-center px-5 pt-14 sm:pt-16 pb-4">
          <button @click="activeTab = 'home'" class="p-2 -ml-2 text-gray-600 active:bg-blue-100/50 rounded-full transition-colors">
            <ArrowLeft class="w-6 h-6" />
          </button>
          <span class="text-blue-500 font-bold text-xl ml-2 tracking-wide">Dr.Du</span>
        </div>

        <!-- Main Content -->
        <div class="flex-1 flex flex-col items-center justify-start px-6 pt-24 pb-10">
          <h2 class="text-[28px] font-bold text-gray-900 mb-4 text-center tracking-tight">
            你好，我是 <span class="text-blue-500">Dr.Du!</span>
          </h2>
          <p class="text-center text-gray-600 text-[15px] leading-relaxed max-w-[280px]">
            科学健康管理从这里开始。我专注于运动生理、营养学和心理健康，为您提供全方位的建议。
          </p>
        </div>

        <!-- Bottom Input Area -->
        <div class="px-5 pb-8 sm:pb-10">
          <div class="mb-5">
            <h3 class="text-[22px] font-bold text-gray-900 leading-tight">早上好，张叔叔，</h3>
            <p class="text-[22px] font-bold text-gray-600 leading-tight">今天想了解点什么？</p>
          </div>
          
          <!-- Suggested Prompts -->
          <div class="flex gap-4 mb-6 overflow-x-auto hide-scrollbar snap-x snap-mandatory -mx-5 px-5 pb-2 pt-1">
            <button class="flex items-center text-left p-4 bg-white/90 backdrop-blur-sm border border-blue-100/50 rounded-[20px] shadow-sm active:bg-blue-50 transition-colors shrink-0 w-[280px] snap-center gap-4">
              <div class="bg-blue-100/60 p-3 rounded-full shrink-0">
                <Leaf class="w-6 h-6 text-blue-600" />
              </div>
              <span class="text-[18px] text-gray-800 font-medium leading-snug">
                帮我生成今天的健康食谱
              </span>
            </button>
            
            <button class="flex items-center text-left p-4 bg-white/90 backdrop-blur-sm border border-blue-100/50 rounded-[20px] shadow-sm active:bg-blue-50 transition-colors shrink-0 w-[280px] snap-center gap-4">
              <div class="bg-indigo-100/60 p-3 rounded-full shrink-0">
                <Moon class="w-6 h-6 text-indigo-600" />
              </div>
              <span class="text-[18px] text-gray-800 font-medium leading-snug">
                分析一下我最近的睡眠质量
              </span>
            </button>

            <button class="flex items-center text-left p-4 bg-white/90 backdrop-blur-sm border border-blue-100/50 rounded-[20px] shadow-sm active:bg-blue-50 transition-colors shrink-0 w-[280px] snap-center gap-4">
              <div class="bg-rose-100/60 p-3 rounded-full shrink-0">
                <Heart class="w-6 h-6 text-rose-600" />
              </div>
              <span class="text-[18px] text-gray-800 font-medium leading-snug">
                血压偏高应该注意什么？
              </span>
            </button>
          </div>

          <!-- Input Box -->
          <div class="relative flex items-center bg-white/90 backdrop-blur-sm border border-blue-100/50 rounded-full p-1.5 shadow-sm">
            <input 
              type="text" 
              placeholder="输入您想了解的健康问题..." 
              class="flex-1 bg-transparent border-none outline-none px-4 text-[15px] text-gray-800 placeholder-gray-400"
            />
            <button class="w-10 h-10 bg-blue-500 rounded-full flex items-center justify-center text-white shadow-md active:scale-95 transition-transform shrink-0">
              <Send class="w-5 h-5 ml-0.5" />
            </button>
          </div>
        </div>
      </div>

      <template v-else>
        <!-- Header -->
        <header v-if="activeTab !== 'home'" class="px-5 pt-14 sm:pt-16 pb-3 shrink-0 flex items-center">
          <h1 class="text-xl font-bold text-gray-900 tracking-tight">
            {{ activeTab === 'sleep' ? '睡眠' : activeTab === 'me' ? '我的' : '健康' }}
          </h1>
        </header>
        <header v-else class="px-5 pt-14 sm:pt-16 pb-3 shrink-0 flex items-center">
          <h1 class="text-xl font-bold text-gray-900 tracking-tight">灵渡健康家</h1>
        </header>

        <!-- Main Content (Scrollable) -->
        <main class="flex-1 overflow-y-auto px-5 space-y-4 pb-32 hide-scrollbar">
          
          <template v-if="activeTab === 'home'">
            <!-- Green Hero Card -->
            <div class="bg-[#2BCA6A] rounded-[24px] p-5 text-white relative overflow-hidden shadow-sm">
              <!-- Background circles -->
              <div class="absolute top-[-20%] right-[-10%] w-56 h-56 bg-white/10 rounded-full"></div>
              <div class="absolute bottom-[-30%] right-[5%] w-40 h-40 bg-white/10 rounded-full"></div>
              
              <div class="relative z-10">
                <div class="flex justify-between items-start mb-6">
                  <div class="pt-2">
                    <p class="text-white/90 text-[15px] mb-1">下午好，</p>
                    <h1 class="text-[28px] font-bold">
                      张奶奶
                    </h1>
                  </div>
                  
                  <div class="flex items-start gap-3">
                    <div class="flex flex-col items-end pt-2">
                      <p class="text-white/90 text-[13px] mb-2">今日健康评分</p>
                      <div class="inline-flex items-center bg-white/20 backdrop-blur-md px-3 py-1 rounded-full text-[13px] font-medium">
                        <span class="mr-1">✨</span> 良好状态
                      </div>
                    </div>
                    <span class="text-[72px] font-bold leading-[0.8] tracking-tighter">86</span>
                  </div>
                </div>
                
                <div class="h-[1px] bg-white/20 w-full mb-3"></div>
                
                <p class="text-[13px] text-white/90 flex items-center gap-1.5">
                  <span class="text-base">🌿</span> 建议下午散步20分钟，促进血液循环
                </p>
              </div>
            </div>

            <!-- 2x2 Grid -->
            <div class="grid grid-cols-2 gap-4">
              <!-- Heart Rate -->
              <div class="bg-[#FFFCF5] rounded-[24px] p-4 shadow-[0_8px_30px_rgba(0,0,0,0.08)] border border-black/[0.03] flex flex-col">
                <div class="flex justify-between items-start mb-4">
                  <span class="text-xl font-bold text-gray-800">心率</span>
                  <Heart class="w-6 h-6 text-red-500" fill="currentColor" />
                </div>
                <div class="flex items-baseline mt-auto mb-3">
                  <span class="text-3xl font-bold text-gray-900 tracking-tight">68</span>
                  <span class="text-sm text-gray-400 ml-1">bpm</span>
                </div>
                <div class="inline-flex items-center px-2 py-0.5 rounded-full bg-[#F0F8F4] self-start">
                  <div class="w-1.5 h-1.5 rounded-full bg-[#00875A] mr-1.5"></div>
                  <span class="text-xs text-[#00875A] font-medium">正常</span>
                </div>
              </div>

              <!-- Blood Oxygen -->
              <div class="bg-[#FFFCF5] rounded-[24px] p-4 shadow-[0_8px_30px_rgba(0,0,0,0.08)] border border-black/[0.03] flex flex-col">
                <div class="flex justify-between items-start mb-4">
                  <span class="text-xl font-bold text-gray-800">血氧</span>
                  <Wind class="w-6 h-6 text-blue-400" />
                </div>
                <div class="flex items-baseline mt-auto mb-3">
                  <span class="text-3xl font-bold text-gray-900 tracking-tight">98</span>
                  <span class="text-sm text-gray-400 ml-1">%</span>
                </div>
                <div class="inline-flex items-center px-2 py-0.5 rounded-full bg-[#F0F8F4] self-start">
                  <div class="w-1.5 h-1.5 rounded-full bg-[#00875A] mr-1.5"></div>
                  <span class="text-xs text-[#00875A] font-medium">正常</span>
                </div>
              </div>

              <!-- Blood Pressure -->
              <div class="bg-[#FFFCF5] rounded-[24px] p-4 shadow-[0_8px_30px_rgba(0,0,0,0.08)] border border-black/[0.03] flex flex-col">
                <div class="flex justify-between items-start mb-4">
                  <span class="text-xl font-bold text-gray-800">血压</span>
                  <LineChart class="w-6 h-6 text-orange-500" />
                </div>
                <div class="flex items-baseline mt-auto mb-3">
                  <span class="text-3xl font-bold text-gray-900 tracking-tight">135</span>
                  <span class="text-lg font-bold text-gray-500">/88</span>
                </div>
                <div class="inline-flex items-center px-2 py-0.5 rounded-full bg-orange-50 self-start">
                  <div class="w-1.5 h-1.5 rounded-full bg-orange-500 mr-1.5"></div>
                  <span class="text-xs text-orange-600 font-medium">偏高</span>
                </div>
              </div>

              <!-- Stress -->
              <div class="bg-[#FFFCF5] rounded-[24px] p-4 shadow-[0_8px_30px_rgba(0,0,0,0.08)] border border-black/[0.03] flex flex-col">
                <div class="flex justify-between items-start mb-4">
                  <span class="text-xl font-bold text-gray-800">压力值</span>
                  <Frown class="w-6 h-6 text-indigo-400" />
                </div>
                <div class="flex items-baseline mt-auto mb-3">
                  <span class="text-2xl font-bold text-gray-900 tracking-tight">轻度</span>
                </div>
                <div class="inline-flex items-center px-2 py-0.5 rounded-full bg-[#F0F8F4] self-start">
                  <div class="w-1.5 h-1.5 rounded-full bg-[#00875A] mr-1.5"></div>
                  <span class="text-xs text-[#00875A] font-medium">正常</span>
                </div>
              </div>
            </div>

            <!-- AI Health Report Card -->
            <div class="bg-[#FFFCF5] rounded-[24px] p-4 shadow-[0_8px_30px_rgba(0,0,0,0.08)] border border-black/[0.03] flex items-center justify-between text-[18px] leading-[12px] mt-[8px] mb-[20px] w-full">
              <div class="flex items-center">
                <div class="w-10 h-10 bg-indigo-50 rounded-full flex items-center justify-center mr-3">
                  <Sparkles class="w-5 h-5 text-indigo-500" />
                </div>
                <div>
                  <h3 class="text-base font-bold text-gray-900">AI 健康报告</h3>
                  <p class="text-xs text-gray-500 mt-0.5">3月25日 · 综合评分 92分</p>
                </div>
              </div>
              <ChevronRight class="w-5 h-5 text-gray-400" />
            </div>

            <!-- SOS Card (Optimized Horizontal Layout) -->
            <div class="bg-gradient-to-r from-[#FFF5F5] to-white border border-[#FFD6D6] rounded-[24px] p-4 flex items-center gap-4 relative overflow-hidden mt-4 shadow-sm mb-[3px]">
              <!-- Left: SOS Button with Ripple -->
              <div class="relative flex items-center justify-center w-16 h-16 shrink-0 ml-1">
                <!-- Outer Ripple -->
                <div class="absolute inset-[-8px] bg-[#FFE5E5] rounded-full opacity-70 animate-ripple"></div>
                <!-- Middle Ripple -->
                <div class="absolute inset-[-2px] bg-[#FFC2C2] rounded-full opacity-80 animate-ripple-delayed"></div>
                <!-- Inner Button -->
                <div class="absolute inset-1 bg-gradient-to-br from-[#FC8181] to-[#E53E3E] rounded-full flex items-center justify-center shadow-[0_4px_10px_rgba(229,62,62,0.3)] active:scale-95 transition-transform cursor-pointer z-10 border-2 border-white">
                  <span class="text-white font-black text-[11px] tracking-wider">SOS</span>
                </div>
              </div>
              
              <!-- Right: Text Content -->
              <div class="flex flex-col flex-1 relative z-10">
                <div class="flex items-center mb-1.5">
                  <div class="bg-[#E53E3E] text-white text-[9px] font-bold px-1.5 py-0.5 rounded-[4px] mr-2 leading-none shadow-sm">紧急</div>
                  <span class="text-[#E53E3E] font-bold text-[15px] tracking-wide">一键求助</span>
                </div>
                <p class="text-[#718096] text-[11px] leading-[1.4]">
                  长按3秒将通知家属及120，并同步实时位置与健康数据。
                </p>
              </div>
            </div>
          </template>

          <template v-if="activeTab === 'health'">
            <!-- Gauge Card -->
            <div class="bg-white rounded-[24px] p-6 shadow-sm flex flex-col items-center mb-4 border border-gray-100/50">
              <div class="relative w-full max-w-[280px] aspect-[2/1] overflow-visible mt-6 mb-2">
                <!-- SVG Gauge -->
                <svg viewBox="0 0 200 110" class="w-full h-full overflow-visible font-sans">
                  <!-- Background arc -->
                  <path d="M 20 100 A 80 80 0 0 1 180 100" fill="none" stroke="#E2E8F0" stroke-width="16" />
                  
                  <!-- Red Dot (Indicator) -->
                  <circle cx="20" cy="100" r="6" fill="#EF4444" />

                  <!-- Ticks -->
                  <template v-for="(_, i) in 51" :key="'tick-'+i">
                    <line 
                      :x1="100 + (i % 5 === 0 ? 62 : 65) * Math.cos(((180 - (i * 180) / 50) * Math.PI) / 180)" 
                      :y1="100 - (i % 5 === 0 ? 62 : 65) * Math.sin(((180 - (i * 180) / 50) * Math.PI) / 180)" 
                      :x2="100 + 68 * Math.cos(((180 - (i * 180) / 50) * Math.PI) / 180)" 
                      :y2="100 - 68 * Math.sin(((180 - (i * 180) / 50) * Math.PI) / 180)" 
                      stroke="#64748B" 
                      :stroke-width="i % 5 === 0 ? 2 : 1.5" 
                    />
                  </template>

                  <!-- Labels -->
                  <template v-for="(val, i) in [0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100]" :key="'label-'+i">
                    <text 
                      :x="100 + 50 * Math.cos(((180 - (i * 180) / 10) * Math.PI) / 180)" 
                      :y="100 - 50 * Math.sin(((180 - (i * 180) / 10) * Math.PI) / 180)" 
                      fill="#475569" 
                      font-size="10" 
                      text-anchor="middle" 
                      dominant-baseline="middle"
                    >
                      {{ val }}
                    </text>
                  </template>
                </svg>
                
                <!-- Center Text -->
                <div class="absolute inset-0 flex flex-col items-center justify-end pb-1">
                  <span class="text-gray-500 text-xl font-medium mb-1">HR</span>
                  <span class="text-[44px] leading-none font-bold text-black tracking-tight">0%</span>
                </div>
              </div>
            </div>

            <!-- 4 Action Buttons -->
            <div class="grid grid-cols-2 gap-3">
              <button class="bg-[#F2545B] text-white rounded-[12px] py-4 px-2 flex items-center justify-center gap-1.5 shadow-sm active:scale-95 transition-transform">
                <Heart class="w-5 h-5" />
                <span class="text-sm font-bold">立即心率检测</span>
              </button>
              <button class="bg-[#F4A261] text-white rounded-[12px] py-4 px-2 flex items-center justify-center gap-1.5 shadow-sm active:scale-95 transition-transform">
                <Droplet class="w-5 h-5" />
                <span class="text-sm font-bold">立即血氧检测</span>
              </button>
              <button class="bg-[#5C6BC0] text-white rounded-[12px] py-4 px-2 flex items-center justify-center gap-1.5 shadow-sm active:scale-95 transition-transform">
                <Activity class="w-5 h-5" />
                <span class="text-sm font-bold">立即血压检测</span>
              </button>
              <button class="bg-[#2A9D8F] text-white rounded-[12px] py-4 px-2 flex items-center justify-center gap-1.5 shadow-sm active:scale-95 transition-transform">
                <Smile class="w-5 h-5" />
                <span class="text-sm font-bold">情绪压力检测</span>
              </button>
            </div>

            <!-- Vitals List -->
            <div class="mt-6 space-y-3">
              <!-- Heart Rate -->
              <div class="bg-white rounded-[20px] px-5 py-4 shadow-sm border border-gray-100/50 relative">
                <div class="flex justify-between items-center">
                  <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-[10px] bg-[#EF4444] flex items-center justify-center text-white shadow-sm">
                      <Heart class="w-5 h-5" />
                    </div>
                    <span class="text-[17px] font-bold text-[#EF4444]">心率</span>
                  </div>
                  <ChevronRight class="w-5 h-5 text-gray-400" />
                </div>
                <div>
                  <div class="text-[28px] font-bold text-gray-800 leading-none mt-2">--</div>
                  <div class="text-[13px] text-gray-400 mt-1">范围 50-99 bpm</div>
                </div>
              </div>

              <!-- Blood Oxygen -->
              <div class="bg-white rounded-[20px] px-5 py-4 shadow-sm border border-gray-100/50 relative">
                <div class="flex justify-between items-center">
                  <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-[10px] bg-[#C81E1E] flex items-center justify-center text-white shadow-sm">
                      <Droplet class="w-5 h-5" />
                    </div>
                    <span class="text-[17px] font-bold text-[#C81E1E]">血氧浓度</span>
                  </div>
                  <ChevronRight class="w-5 h-5 text-gray-400" />
                </div>
                <div>
                  <div class="text-[28px] font-bold text-gray-800 leading-none mt-2">--</div>
                  <div class="text-[13px] text-gray-400 mt-1">--</div>
                </div>
              </div>

              <!-- HRV -->
              <div class="bg-white rounded-[20px] px-5 py-4 shadow-sm border border-gray-100/50 relative">
                <div class="flex justify-between items-center">
                  <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-[10px] bg-[#10B981] flex items-center justify-center text-white shadow-sm">
                      <Activity class="w-5 h-5" />
                    </div>
                    <span class="text-[17px] font-bold text-[#10B981]">心率变异性</span>
                  </div>
                  <ChevronRight class="w-5 h-5 text-gray-400" />
                </div>
                <div>
                  <div class="text-[28px] font-bold text-gray-800 leading-none mt-2">--</div>
                  <div class="text-[13px] text-gray-400 mt-1">--</div>
                </div>
              </div>

              <!-- Blood Pressure -->
              <div class="bg-white rounded-[20px] px-5 py-4 shadow-sm border border-gray-100/50 relative">
                <div class="flex justify-between items-center">
                  <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-[10px] bg-[#5C6BC0] flex items-center justify-center text-white shadow-sm">
                      <LineChart class="w-5 h-5" />
                    </div>
                    <span class="text-[17px] font-bold text-[#5C6BC0]">血压</span>
                  </div>
                  <ChevronRight class="w-5 h-5 text-gray-400" />
                </div>
                <div>
                  <div class="text-[28px] font-bold text-gray-800 leading-none mt-2">--/--</div>
                  <div class="text-[13px] text-gray-400 mt-1">--</div>
                </div>
              </div>

              <!-- Emotional Stress -->
              <div class="bg-white rounded-[20px] px-5 py-4 shadow-sm border border-gray-100/50 relative">
                <div class="flex justify-between items-center">
                  <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-[10px] bg-[#2A9D8F] flex items-center justify-center text-white shadow-sm">
                      <Smile class="w-5 h-5" />
                    </div>
                    <span class="text-[17px] font-bold text-[#2A9D8F]">情绪压力</span>
                  </div>
                  <ChevronRight class="w-5 h-5 text-gray-400" />
                </div>
                <div>
                  <div class="text-[28px] font-bold text-gray-800 leading-none mt-2">--</div>
                  <div class="text-[13px] text-gray-400 mt-1">--</div>
                </div>
              </div>
            </div>
          </template>

          <template v-if="activeTab === 'sleep'">
            <div class="space-y-4">
              <!-- Sleep Analysis Card -->
              <div class="bg-[#4b455f] rounded-[24px] p-6 text-white shadow-md relative">
                <!-- Moon top-right -->
                <div class="absolute top-6 right-6">
                  <Moon class="w-10 h-10 text-yellow-400 fill-yellow-400" />
                </div>
                
                <!-- Score and Stars top-left -->
                <div class="mb-8">
                  <div class="flex items-end gap-3">
                    <span class="text-[56px] font-bold leading-none">82</span>
                    <div class="flex flex-col mb-1">
                      <span class="text-xs text-gray-300 mb-0.5">睡眠分数</span>
                      <span class="text-yellow-400 text-lg">★★★★☆</span>
                    </div>
                  </div>
                </div>
                
                <div class="mb-6">
                </div>
                
                <!-- Sleep Stages Timeline Bar -->
                <div class="mb-4 px-1">
                  <div class="h-10 w-full flex rounded-lg overflow-hidden mb-2">
                    <div class="bg-[#c4b5fd] w-[12%]"></div>
                    <div class="bg-[#8b5cf6] w-[18%]"></div>
                    <div class="bg-[#c4b5fd] w-[15%]"></div>
                    <div class="bg-[#a78bfa] w-[12%]"></div>
                    <div class="bg-[#c4b5fd] w-[10%]"></div>
                    <div class="bg-[#f43f5e] w-[4%]"></div>
                    <div class="bg-[#8b5cf6] w-[14%]"></div>
                    <div class="bg-[#a78bfa] w-[10%]"></div>
                    <div class="bg-[#c4b5fd] w-[5%]"></div>
                  </div>
                  <div class="flex justify-between text-[11px] text-gray-400 font-medium px-1">
                    <span>22:43</span>
                    <span>01:00</span>
                    <span>03:30</span>
                    <span>06:15</span>
                  </div>
                </div>
                
                <!-- Legend -->
                <div class="flex justify-center gap-3 text-[10px] text-gray-300 mb-6">
                  <div class="flex items-center gap-1"><div class="w-2 h-2 bg-[#8b5cf6] rounded-sm"></div>深睡</div>
                  <div class="flex items-center gap-1"><div class="w-2 h-2 bg-[#c4b5fd] rounded-sm"></div>浅睡</div>
                  <div class="flex items-center gap-1"><div class="w-2 h-2 bg-[#a78bfa] rounded-sm"></div>REM</div>
                  <div class="flex items-center gap-1"><div class="w-2 h-2 bg-[#f43f5e] rounded-sm"></div>清醒</div>
                </div>

                <!-- Bottom Stats -->
                <div class="grid grid-cols-3 gap-3">
                  <div class="bg-[#59526e] rounded-xl py-3 flex flex-col items-center justify-center">
                    <div class="text-lg font-bold">22:43</div>
                    <div class="text-[11px] text-gray-300 mt-0.5">入睡时间</div>
                  </div>
                  <div class="bg-[#59526e] rounded-xl py-3 flex flex-col items-center justify-center">
                    <div class="text-lg font-bold">06:15</div>
                    <div class="text-[11px] text-gray-300 mt-0.5">醒来时间</div>
                  </div>
                  <div class="bg-[#59526e] rounded-xl py-3 flex flex-col items-center justify-center">
                    <div class="text-lg font-bold">12分钟</div>
                    <div class="text-[11px] text-gray-300 mt-0.5">入睡时长</div>
                  </div>
                </div>
              </div>

              <!-- Sleep Overview Card -->
              <div class="bg-[#4b455f] rounded-[24px] p-5 text-white shadow-sm">
                <div class="flex justify-between items-center mb-6">
                  <span class="font-bold text-[16px]">睡眠概况</span>
                  <div class="w-6 h-6 rounded-full bg-white/10 flex items-center justify-center">
                    <Info class="w-4 h-4 text-gray-300" />
                  </div>
                </div>
                
                <div class="space-y-4">
                  <div class="pb-4 border-b border-white/10">
                    <span class="text-[15px] text-gray-100">睡眠时长</span>
                  </div>
                  <div class="pb-4 border-b border-white/10">
                    <span class="text-[15px] text-gray-100">在床时长</span>
                  </div>
                  <div class="pb-4 border-b border-white/10">
                    <span class="text-[15px] text-gray-100">睡眠效率</span>
                  </div>
                  <div class="pb-4 border-b border-white/10">
                    <span class="text-[15px] text-gray-100">入睡用时</span>
                  </div>
                </div>
              </div>

              <!-- TCM Sleep Analysis Card -->
              <div class="bg-[#eef7f0] rounded-[24px] p-5 shadow-sm border border-green-100/50">
                <div class="flex items-center gap-2 mb-3">
                  <Leaf class="w-5 h-5 text-green-600" />
                  <span class="font-bold text-green-800 text-[15px]">中医睡眠分析</span>
                </div>
                <p class="text-gray-700 text-[14px] leading-relaxed mb-4">
                  昨夜23点后入睡，属胆经活跃期，建议22:30前入睡以养护肝胆。今夜入睡前可用温水泡脚10分钟，引火归元，有助于改善睡眠质量。
                </p>
                <button class="bg-green-600 text-white text-[13px] font-medium px-4 py-2 rounded-full flex items-center gap-1 active:bg-green-700 transition-colors">
                  AI详细调理方案 <ArrowLeft class="w-3 h-3 rotate-180" />
                </button>
              </div>
            </div>
          </template>

          <template v-if="activeTab === 'me'">
            <div class="space-y-4">
              <!-- Profile Header -->
              <div class="bg-gradient-to-br from-blue-600 to-indigo-700 rounded-[24px] p-6 text-white shadow-lg flex items-center gap-4">
                <div class="w-20 h-20 bg-white rounded-full flex items-center justify-center text-blue-600 text-3xl font-bold shadow-inner">
                  Di
                </div>
                <div>
                  <h2 class="text-2xl font-bold">13800138000</h2>
                  <p class="text-blue-100 text-sm">ID: --</p>
                </div>
              </div>

              <!-- Device Status Card -->
              <div class="bg-white rounded-[24px] p-5 shadow-sm border border-gray-100 flex justify-between items-center">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                    <div class="w-6 h-6 bg-gray-800 rounded-full"></div>
                  </div>
                  <div>
                    <p class="text-xs text-gray-500">设备状态</p>
                    <p class="text-sm font-bold text-green-600">已连接</p>
                  </div>
                </div>
                <div class="h-8 w-[1px] bg-gray-200"></div>
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                    <div class="w-6 h-6 border-2 border-gray-400 rounded-full"></div>
                  </div>
                  <div>
                    <p class="text-xs text-gray-500">设备绑定</p>
                    <p class="text-sm font-bold text-gray-800">未绑定</p>
                  </div>
                  <ChevronRight class="w-5 h-5 text-gray-400" />
                </div>
              </div>

              <!-- Health Services -->
              <div class="bg-white rounded-[24px] p-5 shadow-sm border border-gray-100">
                <h3 class="text-sm font-bold text-gray-500 mb-4">健康服务</h3>
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-blue-50 rounded-xl flex items-center justify-center">
                      <Leaf class="w-6 h-6 text-blue-500" />
                    </div>
                    <div>
                      <p class="text-base font-bold text-gray-800">运动数据</p>
                      <p class="text-xs text-gray-400">记录运动轨迹与消耗</p>
                    </div>
                  </div>
                  <ChevronRight class="w-5 h-5 text-gray-400" />
                </div>
              </div>

              <!-- Devices & Family -->
              <div class="bg-white rounded-[24px] p-5 shadow-sm border border-gray-100">
                <h3 class="text-sm font-bold text-gray-500 mb-4">设备与亲友</h3>
                <div class="space-y-6">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="w-10 h-10 bg-gray-100 rounded-xl flex items-center justify-center">
                        <div class="w-5 h-5 border-2 border-gray-500 rounded-full"></div>
                      </div>
                      <div>
                        <p class="text-base font-bold text-gray-800">设备管理</p>
                        <p class="text-xs text-gray-400">蓝牙连接与设备绑定</p>
                      </div>
                    </div>
                    <ChevronRight class="w-5 h-5 text-gray-400" />
                  </div>
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="w-10 h-10 bg-orange-100 rounded-xl flex items-center justify-center">
                        <Smile class="w-6 h-6 text-orange-500" />
                      </div>
                      <div>
                        <p class="text-base font-bold text-gray-800">亲友管理</p>
                        <p class="text-xs text-gray-400">添加与管理亲友</p>
                      </div>
                    </div>
                    <ChevronRight class="w-5 h-5 text-gray-400" />
                  </div>
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="w-10 h-10 bg-gray-100 rounded-xl flex items-center justify-center">
                        <Heart class="w-6 h-6 text-gray-400" />
                      </div>
                      <div>
                        <p class="text-base font-bold text-gray-800">亲友健康</p>
                        <p class="text-xs text-gray-400">查看亲友健康数据</p>
                      </div>
                    </div>
                    <ChevronRight class="w-5 h-5 text-gray-400" />
                  </div>
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="w-10 h-10 bg-blue-100 rounded-xl flex items-center justify-center">
                        <Sparkles class="w-6 h-6 text-blue-500" />
                      </div>
                      <div>
                        <p class="text-base font-bold text-gray-800">小哲管家绑定</p>
                        <p class="text-xs text-gray-400">与小哲智能AI管家互动</p>
                      </div>
                    </div>
                    <ChevronRight class="w-5 h-5 text-gray-400" />
                  </div>
                </div>
              </div>
              
              <!-- Logout Button -->
              <button class="w-full bg-white rounded-[24px] p-4 text-red-500 font-bold shadow-sm border border-gray-100 flex items-center justify-center gap-2">
                <TestTube class="w-5 h-5" />
                退出登录
              </button>
            </div>
          </template>

        </main>

        <!-- Bottom Navigation (iOS Glassmorphism) -->
        <nav class="absolute bottom-0 w-full bg-[#FFFCF5]/80 backdrop-blur-2xl border-t border-gray-200/30 px-6 pt-4 pb-8 sm:pb-10 flex justify-between items-center z-50">
          <NavItem label="首页" :active="activeTab === 'home'" @click="activeTab = 'home'">
            <Home class="w-6 h-6" />
          </NavItem>
          <NavItem label="健康" :active="activeTab === 'health'" @click="activeTab = 'health'">
            <Activity class="w-6 h-6" />
          </NavItem>
          
          <!-- Du Center Button -->
          <div class="flex flex-col items-center justify-center cursor-pointer relative z-10" @click="activeTab = 'du'">
            <div 
              class="w-16 h-12 rounded-2xl flex items-center justify-center shadow-sm transition-transform active:scale-95 text-blue-500 bg-[#FFFCF5]"
              :style="{
                background: 'linear-gradient(#FFFCF5, #FFFCF5) padding-box, linear-gradient(to top right, #3b82f6, #22d3ee) border-box',
                border: '2px solid transparent'
              }"
            >
              <span class="text-xl font-bold tracking-wide">Du</span>
            </div>
          </div>

          <NavItem label="睡眠" :active="activeTab === 'sleep'" @click="activeTab = 'sleep'">
            <Moon class="w-6 h-6" />
          </NavItem>
          <NavItem label="我的" :active="activeTab === 'me'" @click="activeTab = 'me'">
            <User class="w-6 h-6" />
          </NavItem>
        </nav>

        <!-- Home Indicator (Desktop only) -->
        <div class="absolute bottom-2 inset-x-0 pointer-events-none hidden sm:flex justify-center z-50">
          <div class="w-[134px] h-[5px] bg-black/30 rounded-full"></div>
        </div>
      </template>

    </div>
  </div>
</template>

<style scoped>
@keyframes ripple {
  0% {
    transform: scale(0.8);
    opacity: 0.8;
  }
  100% {
    transform: scale(1.3);
    opacity: 0;
  }
}

.animate-ripple {
  animation: ripple 2s cubic-bezier(0, 0, 0.2, 1) infinite;
}

.animate-ripple-delayed {
  animation: ripple 2s cubic-bezier(0, 0, 0.2, 1) 1s infinite;
}
</style>
