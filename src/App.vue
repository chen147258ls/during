<script setup lang="ts">
import { ref } from 'vue';
import { 
  Leaf, Heart, Wind, LineChart, Frown, Moon, Home, Activity, 
  Bot, User, ChevronRight, ChevronLeft, Sparkles, Droplet, Smile, TestTube, 
  Thermometer, ArrowLeft, Send, Info, CircleHelp, Battery, Bluetooth, Settings, ChevronDown, ChevronUp,
  Headphones, Hexagon, Plus
} from 'lucide-vue-next';
import NavItem from './components/NavItem.vue';

const activeTab = ref('home');
const sleepPeriod = ref('day');
const bloodOxygenPeriod = ref('month');

const expandedSettings = ref({
  heartRate: false,
  bloodOxygen: false,
  sleep: false,
  bloodPressure: false,
  stress: false
});

const ringSettings = ref({
  heartRate: {
    autoDetect: true,
    excessWarning: false,
    upperLimit: 120,
    lowerLimit: 50
  },
  bloodOxygen: {
    autoDetect: false,
    excessWarning: false,
    upperLimit: 100,
    lowerLimit: 90
  },
  sleep: {
    switch: true,
    customPeriod: false,
    startTime: '22:00',
    duration: '8 h'
  },
  bloodPressure: {
    autoDetect: true,
    excessWarning: false,
    systolicUpper: 140,
    diastolicLower: 60
  },
  stress: {
    autoDetect: true
  }
});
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

      <div 
        v-else-if="activeTab === 'bloodOxygen'"
        class="absolute inset-0 z-40 flex flex-col bg-[#F8F6ED]"
      >
        <!-- Header -->
        <div class="flex items-center justify-between px-5 pt-14 sm:pt-16 pb-4 shrink-0">
          <button @click="activeTab = 'home'" class="p-2 -ml-2 text-gray-900 active:bg-black/5 rounded-full transition-colors">
            <ArrowLeft class="w-7 h-7" stroke-width="2.5" />
          </button>
          <span class="text-gray-900 font-bold text-[19px] tracking-wide">血氧浓度</span>
          <button class="p-2 -mr-2 text-gray-900 active:bg-black/5 rounded-full transition-colors">
            <CircleHelp class="w-7 h-7" stroke-width="2" />
          </button>
        </div>

        <!-- Scrollable Content -->
        <div class="flex-1 overflow-y-auto hide-scrollbar pb-10">
          <!-- Period Toggle -->
          <div class="px-5 mb-5">
          <div class="bg-[#EBE7D9] p-1.5 rounded-[16px] flex gap-1 w-full">
            <button
              @click="bloodOxygenPeriod = 'day'"
              :class="['flex-1 py-2 text-[15px] font-medium rounded-[12px] transition-colors', bloodOxygenPeriod === 'day' ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-500']"
            >日</button>
            <button
              @click="bloodOxygenPeriod = 'week'"
              :class="['flex-1 py-2 text-[15px] font-medium rounded-[12px] transition-colors', bloodOxygenPeriod === 'week' ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-500']"
            >周</button>
            <button
              @click="bloodOxygenPeriod = 'month'"
              :class="['flex-1 py-2 text-[15px] font-medium rounded-[12px] transition-colors', bloodOxygenPeriod === 'month' ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-500']"
            >月</button>
          </div>
        </div>

        <!-- Date Switcher -->
        <div class="flex items-center justify-between px-5 mb-6">
          <button class="p-1 text-gray-900 hover:text-gray-600 active:scale-95 transition-all">
            <svg viewBox="0 0 24 24" class="w-5 h-5 fill-current"><path d="M15 18l-6-6 6-6v12z"/></svg>
          </button>
          <span class="text-[15px] font-medium text-gray-800 tracking-wider font-mono">2026/03/01 - 2026/03/31</span>
          <button class="p-1 text-gray-900 hover:text-gray-600 active:scale-95 transition-all">
            <svg viewBox="0 0 24 24" class="w-5 h-5 fill-current"><path d="M9 18l6-6-6-6v12z"/></svg>
          </button>
        </div>

        <!-- Main Value -->
        <div class="flex flex-col items-center mb-6">
          <span class="text-[32px] font-bold text-gray-900 leading-none tracking-widest">--</span>
          <span class="text-[16px] text-gray-400 mt-2 tracking-widest">--</span>
        </div>

        <!-- Chart Area -->
        <div class="px-5 mb-6 relative h-[200px]">
          <!-- Y-axis labels -->
          <div class="absolute right-5 top-0 bottom-8 flex flex-col justify-between items-end text-[12px] text-gray-800 font-mono z-10">
            <span>%</span>
            <span>100</span>
            <span>95</span>
            <span>90</span>
          </div>
          
          <!-- Dashed lines -->
          <div class="absolute left-5 right-14 top-0 bottom-8 flex flex-col justify-between z-0">
            <div class="h-[1px]"></div>
            <div class="h-[1px] border-b border-dashed border-gray-400"></div>
            <div class="h-[1px] border-b border-dashed border-gray-400"></div>
            <div class="h-[1px] border-b border-dashed border-gray-400"></div>
          </div>
          
          <!-- X-axis line -->
          <div class="absolute left-5 right-5 bottom-8 h-[2px] bg-gray-800 z-10"></div>
          
          <!-- X-axis labels -->
          <div class="absolute left-5 right-5 bottom-0 flex justify-between text-[12px] text-gray-600 font-mono">
            <span>03/01</span>
            <span>03/08</span>
            <span>03/16</span>
            <span>03/24</span>
            <span>03/31</span>
          </div>
        </div>

        <!-- Legend -->
        <div class="flex justify-center items-center gap-6 mb-5">
          <div class="flex items-center gap-2">
            <div class="w-3.5 h-3.5 rounded-full bg-[#E54D4D]"></div>
            <span class="text-[14px] text-gray-800 font-medium">&lt; 90%</span>
          </div>
          <div class="flex items-center gap-2">
            <div class="w-3.5 h-3.5 rounded-full bg-[#F2C94C]"></div>
            <span class="text-[14px] text-gray-800 font-medium">90-94%</span>
          </div>
          <div class="flex items-center gap-2">
            <div class="w-3.5 h-3.5 rounded-full bg-[#6FCF97]"></div>
            <span class="text-[14px] text-gray-800 font-medium">95-100%</span>
          </div>
        </div>

        <!-- Stats Card -->
        <div class="px-5 mb-3">
          <div class="bg-transparent rounded-[24px] py-4 px-4 border border-gray-300/60 flex justify-between items-center">
            <div class="flex flex-col items-center flex-1">
              <span class="text-[24px] font-bold text-gray-900 mb-3 tracking-widest">--</span>
              <span class="text-[15px] text-gray-500 font-medium">平均</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <span class="text-[24px] font-bold text-gray-900 mb-3 tracking-widest">--</span>
              <span class="text-[15px] text-gray-500 font-medium">最低</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <span class="text-[24px] font-bold text-gray-900 mb-3 tracking-widest">--</span>
              <span class="text-[15px] text-gray-500 font-medium">最大</span>
            </div>
          </div>
        </div>

        <!-- Status Card -->
        <div class="px-5 pb-4">
          <div class="bg-[#EBE7D9]/60 rounded-[24px] p-6 flex justify-between items-center border border-gray-300/30">
            <span class="text-[17px] text-gray-800 font-medium">月均血氧状态</span>
            <span class="text-[17px] text-gray-800 font-medium tracking-widest">--</span>
          </div>
        </div>

        <!-- AI Analysis Card -->
        <div class="px-5 pb-6">
          <div class="bg-white/60 rounded-[24px] p-5 border border-gray-300/40 shadow-sm">
            <div class="flex items-center mb-3">
              <div class="w-8 h-8 bg-indigo-50 rounded-full flex items-center justify-center mr-2.5">
                <Sparkles class="w-4 h-4 text-indigo-500" />
              </div>
              <h3 class="text-[16px] font-bold text-gray-900">AI 血氧分析</h3>
            </div>
            <p class="text-[14px] text-gray-600 leading-relaxed">
              根据近期数据，您的血氧浓度保持在健康水平（95%以上）。建议继续保持规律作息，适当进行有氧运动以维持良好的心肺功能。
            </p>
          </div>
        </div>
        
        </div> <!-- End Scrollable Content -->
      </div>

      <div 
        v-else-if="activeTab === 'smartRing'"
        class="absolute inset-0 z-40 flex flex-col bg-[#F8F6ED]"
      >
        <!-- Header -->
        <div class="flex items-center justify-between px-5 pt-14 sm:pt-16 pb-4 shrink-0">
          <button @click="activeTab = 'me'" class="p-2 -ml-2 text-gray-900 active:bg-black/5 rounded-full transition-colors">
            <ArrowLeft class="w-7 h-7" stroke-width="2.5" />
          </button>
          <span class="text-gray-900 font-bold text-[19px] tracking-wide">设备管理</span>
          <div class="w-7 h-7"></div> <!-- Empty div for balance -->
        </div>

        <!-- Scrollable Content -->
        <div class="flex-1 overflow-y-auto hide-scrollbar px-5 pb-10">
          <!-- Device Image & Status -->
          <div class="bg-white rounded-[24px] p-6 shadow-sm border border-gray-100 mb-6 flex flex-col items-center">
            <!-- Ring SVG -->
            <div class="w-32 h-32 relative mb-4 flex items-center justify-center">
              <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow-lg absolute inset-0">
                <circle cx="50" cy="50" r="40" fill="none" stroke="#2a2a2a" stroke-width="12" />
                <circle cx="50" cy="50" r="40" fill="none" stroke="#e5e5e5" stroke-width="12" stroke-dasharray="251.2" stroke-dashoffset="180" />
                <circle cx="50" cy="10" r="4" fill="#6FCF97" />
              </svg>
              <!-- Inner ring highlight -->
              <div class="w-16 h-16 rounded-full border-4 border-gray-100/50 absolute"></div>
            </div>
            <h2 class="text-[22px] font-bold text-gray-900 mb-1">灵渡智能戒指 Gen 2</h2>
            <p class="text-[13px] text-gray-400 font-mono mb-2">SN: LD-R2-98A7B6C5</p>
            <div class="flex items-center gap-2 mb-4">
              <div class="w-2 h-2 rounded-full bg-[#6FCF97]"></div>
              <span class="text-[15px] text-[#6FCF97] font-medium">已连接</span>
            </div>
            
            <!-- Battery & Sync -->
            <div class="flex w-full gap-4 mt-2">
              <div class="flex-1 bg-gray-50 rounded-2xl p-4 flex flex-col items-center">
                <span class="text-[13px] text-gray-500 mb-1">剩余电量</span>
                <div class="flex items-baseline gap-1">
                  <span class="text-[24px] font-bold text-gray-900">85</span>
                  <span class="text-[14px] text-gray-500">%</span>
                </div>
                <span class="text-[11px] text-gray-400 mt-1">约可用 5 天</span>
              </div>
              <div class="flex-1 bg-gray-50 rounded-2xl p-4 flex flex-col items-center">
                <span class="text-[13px] text-gray-500 mb-1">上次同步</span>
                <span class="text-[18px] font-bold text-gray-900 mt-1">10:42</span>
                <span class="text-[11px] text-gray-400 mt-2">今天</span>
              </div>
            </div>
          </div>

          <!-- Settings -->
          <div class="bg-white rounded-[24px] shadow-sm border border-gray-100 mb-6 overflow-hidden">
            <div class="p-5 pb-2">
              <h3 class="text-sm font-bold text-gray-500 mb-2">健康监测设置</h3>
            </div>
            <div class="flex flex-col">
              
              <!-- Heart Rate -->
              <div class="border-b border-gray-50 last:border-0">
                <div class="flex items-center justify-between p-5 cursor-pointer active:bg-gray-50 transition-colors" @click="expandedSettings.heartRate = !expandedSettings.heartRate">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-red-50 rounded-xl flex items-center justify-center">
                      <Heart class="w-5 h-5 text-red-500" />
                    </div>
                    <div>
                      <p class="text-base font-bold text-gray-800">心率设置</p>
                      <p class="text-xs text-gray-400">全天心率监测与预警</p>
                    </div>
                  </div>
                  <ChevronDown :class="{ 'rotate-180': expandedSettings.heartRate }" class="w-5 h-5 text-gray-400 transition-transform" />
                </div>
                
                <div v-if="expandedSettings.heartRate" class="px-5 pb-5 pt-2 bg-gray-50/30">
                  <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-5">
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自动检测</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.heartRate.autoDetect ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.heartRate.autoDetect = !ringSettings.heartRate.autoDetect">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.heartRate.autoDetect ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自动检测时间间隔</span>
                      <ChevronRight class="w-5 h-5 text-gray-300" />
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">超额预警</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.heartRate.excessWarning ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.heartRate.excessWarning = !ringSettings.heartRate.excessWarning">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.heartRate.excessWarning ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">预警上限</span>
                      <span class="text-[16px] text-gray-900">{{ ringSettings.heartRate.upperLimit }}</span>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">预警下限</span>
                      <span class="text-[16px] text-gray-900">{{ ringSettings.heartRate.lowerLimit }}</span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Blood Oxygen -->
              <div class="border-b border-gray-50 last:border-0">
                <div class="flex items-center justify-between p-5 cursor-pointer active:bg-gray-50 transition-colors" @click="expandedSettings.bloodOxygen = !expandedSettings.bloodOxygen">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-blue-50 rounded-xl flex items-center justify-center">
                      <Wind class="w-5 h-5 text-blue-500" />
                    </div>
                    <div>
                      <p class="text-base font-bold text-gray-800">血氧设置</p>
                      <p class="text-xs text-gray-400">连续血氧监测与预警</p>
                    </div>
                  </div>
                  <ChevronDown :class="{ 'rotate-180': expandedSettings.bloodOxygen }" class="w-5 h-5 text-gray-400 transition-transform" />
                </div>
                
                <div v-if="expandedSettings.bloodOxygen" class="px-5 pb-5 pt-2 bg-gray-50/30">
                  <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-5">
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自动检测</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.bloodOxygen.autoDetect ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.bloodOxygen.autoDetect = !ringSettings.bloodOxygen.autoDetect">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.bloodOxygen.autoDetect ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自动检测时间间隔</span>
                      <ChevronRight class="w-5 h-5 text-gray-300" />
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">超额预警</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.bloodOxygen.excessWarning ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.bloodOxygen.excessWarning = !ringSettings.bloodOxygen.excessWarning">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.bloodOxygen.excessWarning ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">预警上限</span>
                      <span class="text-[16px] text-gray-900">{{ ringSettings.bloodOxygen.upperLimit }}</span>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">预警下限</span>
                      <span class="text-[16px] text-gray-900">{{ ringSettings.bloodOxygen.lowerLimit }}</span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Sleep -->
              <div class="border-b border-gray-50 last:border-0">
                <div class="flex items-center justify-between p-5 cursor-pointer active:bg-gray-50 transition-colors" @click="expandedSettings.sleep = !expandedSettings.sleep">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-indigo-50 rounded-xl flex items-center justify-center">
                      <Moon class="w-5 h-5 text-indigo-500" />
                    </div>
                    <div>
                      <p class="text-base font-bold text-gray-800">睡眠设置</p>
                      <p class="text-xs text-gray-400">高级睡眠分析与时间段</p>
                    </div>
                  </div>
                  <ChevronDown :class="{ 'rotate-180': expandedSettings.sleep }" class="w-5 h-5 text-gray-400 transition-transform" />
                </div>
                
                <div v-if="expandedSettings.sleep" class="px-5 pb-5 pt-2 bg-gray-50/30">
                  <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-5">
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">睡眠开关</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.sleep.switch ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.sleep.switch = !ringSettings.sleep.switch">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.sleep.switch ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自定义睡眠时间段</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.sleep.customPeriod ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.sleep.customPeriod = !ringSettings.sleep.customPeriod">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.sleep.customPeriod ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-400">起始时间</span>
                      <span class="text-[16px] text-gray-400">{{ ringSettings.sleep.startTime }}</span>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-400">睡眠时长</span>
                      <span class="text-[16px] text-gray-400">{{ ringSettings.sleep.duration }}</span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Blood Pressure -->
              <div class="border-b border-gray-50 last:border-0">
                <div class="flex items-center justify-between p-5 cursor-pointer active:bg-gray-50 transition-colors" @click="expandedSettings.bloodPressure = !expandedSettings.bloodPressure">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-orange-50 rounded-xl flex items-center justify-center">
                      <Activity class="w-5 h-5 text-orange-500" />
                    </div>
                    <div>
                      <p class="text-base font-bold text-gray-800">血压设置</p>
                      <p class="text-xs text-gray-400">血压趋势监测与预警</p>
                    </div>
                  </div>
                  <ChevronDown :class="{ 'rotate-180': expandedSettings.bloodPressure }" class="w-5 h-5 text-gray-400 transition-transform" />
                </div>
                
                <div v-if="expandedSettings.bloodPressure" class="px-5 pb-5 pt-2 bg-gray-50/30">
                  <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-5">
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自动检测</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.bloodPressure.autoDetect ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.bloodPressure.autoDetect = !ringSettings.bloodPressure.autoDetect">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.bloodPressure.autoDetect ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自动检测时间间隔</span>
                      <ChevronRight class="w-5 h-5 text-gray-300" />
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">超额预警</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.bloodPressure.excessWarning ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.bloodPressure.excessWarning = !ringSettings.bloodPressure.excessWarning">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.bloodPressure.excessWarning ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">收缩压预警上限</span>
                      <span class="text-[16px] text-gray-900">{{ ringSettings.bloodPressure.systolicUpper }}</span>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">舒张压预警下限</span>
                      <span class="text-[16px] text-gray-900">{{ ringSettings.bloodPressure.diastolicLower }}</span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Emotional Stress -->
              <div class="border-b border-gray-50 last:border-0">
                <div class="flex items-center justify-between p-5 cursor-pointer active:bg-gray-50 transition-colors" @click="expandedSettings.stress = !expandedSettings.stress">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-purple-50 rounded-xl flex items-center justify-center">
                      <Smile class="w-5 h-5 text-purple-500" />
                    </div>
                    <div>
                      <p class="text-base font-bold text-gray-800">情绪压力开关</p>
                      <p class="text-xs text-gray-400">全天情绪与压力监测</p>
                    </div>
                  </div>
                  <ChevronDown :class="{ 'rotate-180': expandedSettings.stress }" class="w-5 h-5 text-gray-400 transition-transform" />
                </div>
                
                <div v-if="expandedSettings.stress" class="px-5 pb-5 pt-2 bg-gray-50/30">
                  <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-5">
                    <div class="flex items-center justify-between">
                      <span class="text-[16px] text-gray-900">自动检测</span>
                      <div class="w-[50px] h-[30px] rounded-full relative cursor-pointer transition-colors duration-300" :class="ringSettings.stress.autoDetect ? 'bg-blue-500' : 'bg-gray-200'" @click="ringSettings.stress.autoDetect = !ringSettings.stress.autoDetect">
                        <div class="absolute top-[2px] w-[26px] h-[26px] bg-white rounded-full shadow-md transition-all duration-300" :class="ringSettings.stress.autoDetect ? 'left-[22px]' : 'left-[2px]'"></div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

            </div>
          </div>

          <!-- Device Actions -->
          <div class="bg-white rounded-[24px] p-5 shadow-sm border border-gray-100 mb-6">
            <h3 class="text-sm font-bold text-gray-500 mb-4">设备操作</h3>
            <div class="space-y-6">
              <div class="flex items-center justify-between cursor-pointer active:opacity-70">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 bg-gray-50 rounded-xl flex items-center justify-center">
                    <Sparkles class="w-5 h-5 text-gray-600" />
                  </div>
                  <div>
                    <p class="text-base font-bold text-gray-800">固件升级</p>
                    <p class="text-xs text-gray-400">当前版本 v2.1.4 (已是最新)</p>
                  </div>
                </div>
                <ChevronRight class="w-5 h-5 text-gray-400" />
              </div>
              
              <div class="flex items-center justify-between cursor-pointer active:opacity-70">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 bg-gray-50 rounded-xl flex items-center justify-center">
                    <Info class="w-5 h-5 text-gray-600" />
                  </div>
                  <div>
                    <p class="text-base font-bold text-gray-800">设备信息</p>
                    <p class="text-xs text-gray-400">序列号、MAC地址等</p>
                  </div>
                </div>
                <ChevronRight class="w-5 h-5 text-gray-400" />
              </div>
            </div>
          </div>

          <!-- Unbind Button -->
          <button class="w-full bg-white rounded-[24px] p-4 text-red-500 font-bold shadow-sm border border-gray-100 flex items-center justify-center gap-2 active:scale-95 transition-transform mb-6">
            解除绑定
          </button>
        </div>
      </div>

      <template v-else>
        <!-- Header -->
        <header v-if="activeTab !== 'home'" class="px-5 pt-14 sm:pt-16 pb-3 shrink-0 flex items-center justify-between">
          <template v-if="activeTab === 'me'">
            <button class="bg-gray-100/80 hover:bg-gray-200 text-gray-800 px-4 py-2 rounded-full flex items-center gap-2 text-[15px] font-bold transition-colors">
              <Headphones class="w-5 h-5" />
              帮助与客服
            </button>
            <div class="flex items-center gap-4">
              <button class="text-gray-800 hover:text-black transition-colors">
                <Moon class="w-7 h-7" />
              </button>
              <button class="text-gray-800 hover:text-black transition-colors">
                <Hexagon class="w-7 h-7" />
              </button>
            </div>
          </template>
          <template v-else>
            <h1 class="text-xl font-bold text-gray-900 tracking-tight">
              {{ activeTab === 'sleep' ? '睡眠' : '健康' }}
            </h1>
            
            <!-- Period Toggle (Only on Sleep tab) -->
            <div v-if="activeTab === 'sleep'" class="bg-gray-200/60 p-0.5 rounded-full flex gap-0.5 w-[120px]">
              <button
                @click="sleepPeriod = 'day'"
                :class="['flex-1 py-0.5 text-[12px] font-medium rounded-full transition-colors', sleepPeriod === 'day' ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-500']"
              >日</button>
              <button
                @click="sleepPeriod = 'week'"
                :class="['flex-1 py-0.5 text-[12px] font-medium rounded-full transition-colors', sleepPeriod === 'week' ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-500']"
              >周</button>
              <button
                @click="sleepPeriod = 'month'"
                :class="['flex-1 py-0.5 text-[12px] font-medium rounded-full transition-colors', sleepPeriod === 'month' ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-500']"
              >月</button>
            </div>
          </template>
        </header>
        <header v-else class="px-5 pt-14 sm:pt-16 pb-3 shrink-0 flex items-center justify-between">
          <h1 class="text-xl font-bold text-gray-900 tracking-tight">灵渡健康家</h1>
          <div class="flex items-center gap-3 bg-white/60 backdrop-blur-md px-3 py-1.5 rounded-full border border-gray-200/50 shadow-sm">
            <div class="flex items-center gap-1.5">
              <div class="w-2 h-2 rounded-full bg-[#00875A]"></div>
              <span class="text-[13px] text-gray-700 font-medium">已连接</span>
            </div>
            <div class="w-[1px] h-3.5 bg-gray-300"></div>
            <div class="flex items-center gap-1 text-gray-700">
              <span class="text-[13px] font-medium font-mono">85%</span>
              <Battery class="w-4 h-4 -rotate-90" />
            </div>
          </div>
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
              <div @click="activeTab = 'bloodOxygen'" class="bg-[#FFFCF5] rounded-[24px] p-4 shadow-[0_8px_30px_rgba(0,0,0,0.08)] border border-black/[0.03] flex flex-col cursor-pointer active:scale-95 transition-transform">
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
              <div @click="activeTab = 'bloodOxygen'" class="bg-white rounded-[20px] px-5 py-4 shadow-sm border border-gray-100/50 relative cursor-pointer active:scale-95 transition-transform">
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
              <!-- Date Switcher -->
              <div class="flex items-center justify-center py-1 mb-1">
                <button class="p-2 text-gray-400 hover:text-gray-600 active:scale-95 transition-all">
                  <ChevronLeft class="w-5 h-5" />
                </button>
                <span class="mx-4 text-[17px] font-medium text-gray-700 tracking-wider font-mono">2026/03/29</span>
                <button class="p-2 text-gray-400 hover:text-gray-600 active:scale-95 transition-all">
                  <ChevronRight class="w-5 h-5" />
                </button>
              </div>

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
                    <span class="text-[15px] text-gray-100">深度睡眠</span>
                  </div>
                  <div class="pb-4 border-b border-white/10">
                    <span class="text-[15px] text-gray-100">浅度睡眠</span>
                  </div>
                  <div class="pb-4 border-b border-white/10">
                    <span class="text-[15px] text-gray-100">清醒状态</span>
                  </div>
                  <div class="pb-4 border-b border-white/10">
                    <span class="text-[15px] text-gray-100">快速眼动</span>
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
              <!-- Login Section -->
              <div class="flex items-center justify-between px-2 pt-2 pb-6 cursor-pointer active:opacity-70 transition-opacity">
                <div class="flex items-center gap-4">
                  <div class="w-[72px] h-[72px] bg-gray-200 rounded-full flex items-center justify-center overflow-hidden">
                    <User class="w-10 h-10 text-white mt-2" />
                  </div>
                  <div class="flex flex-col justify-center">
                    <h2 class="text-[24px] font-bold text-gray-900 leading-tight mb-1">立即登录</h2>
                    <p class="text-[14px] text-gray-500">解锁全部功能，畅享JR完整体验</p>
                  </div>
                </div>
                <ChevronRight class="w-6 h-6 text-gray-800" />
              </div>

              <!-- Device Status Card -->
              <div class="rounded-[24px] py-4 px-10 flex justify-between items-center">
                <!-- Left: Bluetooth -->
                <div class="flex flex-col items-center gap-2">
                  <div class="w-[48px] h-[48px] rounded-full border-[1.5px] border-gray-900 flex items-center justify-center">
                    <Bluetooth class="w-6 h-6 text-gray-900" stroke-width="1.5" />
                  </div>
                  <span class="text-[13px] text-gray-900 font-medium tracking-wide">未连接</span>
                </div>

                <!-- Center: Empty Space -->
                <div class="relative flex-1 flex items-center justify-center">
                </div>

                <!-- Right: Add/Connect -->
                <div class="flex flex-col items-center gap-2">
                  <div class="w-[48px] h-[48px] rounded-full border-[1.5px] border-gray-900 flex items-center justify-center">
                    <Plus class="w-7 h-7 text-gray-900" stroke-width="1" />
                  </div>
                  <span class="text-[13px] text-gray-900 font-medium tracking-wide">去连接</span>
                </div>
              </div>

              <!-- Devices & Family -->
              <div class="bg-white rounded-[24px] p-5 shadow-sm border border-gray-100">
                <h3 class="text-sm font-bold text-gray-500 mb-4">设备与亲友</h3>
                <div class="space-y-6">
                  <div @click="activeTab = 'smartRing'" class="flex items-center justify-between cursor-pointer active:scale-95 transition-transform">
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
