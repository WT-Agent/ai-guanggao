<template>
  <section class="nomads-showcase-section">
    <div class="showcase-header">
      <div class="header-left">
        <h2 class="showcase-title">实战案例与爆款模板库 (Nomads Showcase)</h2>
        <p class="showcase-subtitle">精选高传播广告创意方案，点击“一键套用”快速生成专业文案</p>
      </div>
      <span class="showcase-badge">已收录 {{ showcaseItems.length }} 个广告策划实战模板</span>
    </div>

    <div class="showcase-grid">
      <div 
        v-for="item in showcaseItems" 
        :key="item.id" 
        class="glass-card showcase-card"
      >
        <div class="card-header">
          <span class="scenario-tag">{{ item.tag }}</span>
          <span class="usage-count">{{ item.usageCount }} 次应用</span>
        </div>

        <div class="card-content">
          <h3 class="item-title">{{ item.title }}</h3>
          <p class="item-prompt">“{{ item.prompt }}”</p>
        </div>

        <div class="card-action">
          <button class="apply-btn" @click="applyTemplate(item)">
            <span>一键套用</span>
            <svg class="arrow-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue';

export interface ShowcaseItem {
  id: string;
  tag: string;
  title: string;
  prompt: string;
  adType?: string;
  mediaChannel?: string;
  emotionalAppeal?: string;
  usageCount: string;
}

const emit = defineEmits<{
  (e: 'apply-template', payload: {
    prompt: string;
    adType?: string;
    mediaChannel?: string;
    emotionalAppeal?: string;
  }): void;
}>();

const showcaseItems = computed<ShowcaseItem[]>(() => [
  {
    id: 'guanggao-1',
    tag: '茶饮烘焙',
    title: '新茶饮品牌洗脑 Slogan 与分众电梯案',
    prompt: '针对年轻白领与学生群体，主打全压榨鲜果与零反式脂肪酸，需包含一句压韵洗脑的主 Slogan，电梯高频黄金15秒文案与视觉画面。',
    adType: '品牌爆款广告 Slogan 与主视觉',
    mediaChannel: '楼宇电梯广告',
    emotionalAppeal: '幽默反转洗脑',
    usageCount: '41.2k'
  },
  {
    id: 'guanggao-2',
    tag: '智能家居',
    title: '智能安防指纹锁电梯爆款安全广告',
    prompt: '面向三四线家庭与都市新婚夫妻，主打3D人脸识别与防撬锁警报，撰写直击家庭安全焦虑的电梯广告与极具说服力的金句。',
    adType: '分众电梯/户外大牌广告文案',
    mediaChannel: '楼宇电梯广告',
    emotionalAppeal: '痛点焦虑共鸣',
    usageCount: '36.8k'
  },
  {
    id: 'guanggao-3',
    tag: '汽车出行',
    title: '新能源豪华SUV户外大牌与主视觉',
    prompt: '针对中产阶级精英人群，主打1200km超长续航与零重力尊享座椅，设计机场与高速公路户外大牌主视觉文案与高奢品牌故事。',
    adType: '品牌爆款广告 Slogan 与主视觉',
    mediaChannel: '户外大屏海报',
    emotionalAppeal: '高级感品牌向',
    usageCount: '48.5k'
  },
  {
    id: 'guanggao-4',
    tag: '数码家电',
    title: '618 大促旗舰耳机 15s 信息流脚本',
    prompt: '针对Z世代游戏玩家与音乐发烧友，主打超低延迟与主动降噪，撰写黄金3秒震撼痛点开头、前后对比场景与618限时破价促单Call-to-Action。',
    adType: '信息流短视频广告脚本 (15-30s)',
    mediaChannel: '社交信息流',
    emotionalAppeal: '性价比极致诱惑',
    usageCount: '52.1k'
  },
  {
    id: 'guanggao-5',
    tag: '传统白酒',
    title: '高端酱香白酒中秋节点营销广告全案',
    prompt: '面向商务宴请与中秋送礼人群，主打百年古法酿造与尊贵礼盒，撰写情感温情向品牌广告主文案、朋友圈海报与视听分镜指导。',
    adType: '节日节点营销广告全案',
    mediaChannel: '社交信息流',
    emotionalAppeal: '高级感品牌向',
    usageCount: '33.4k'
  },
  {
    id: 'guanggao-6',
    tag: '智能家电',
    title: '全自动洗地扫地机全渠道传播案',
    prompt: '面向养宠家庭与新手妈妈，主打彻底解放双手与高温自清洁消毒，设计广播音频洗脑口吻与电梯高频促单闭环。',
    adType: '分众电梯/户外大牌广告文案',
    mediaChannel: '广播音频',
    emotionalAppeal: '痛点焦虑共鸣',
    usageCount: '29.7k'
  }
]);

function applyTemplate(item: ShowcaseItem) {
  emit('apply-template', {
    prompt: item.prompt,
    adType: item.adType,
    mediaChannel: item.mediaChannel,
    emotionalAppeal: item.emotionalAppeal
  });
}
</script>

<style scoped>
.nomads-showcase-section {
  margin-top: 2rem;
  width: 100%;
}

.showcase-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--card-border);
}

.showcase-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.showcase-subtitle {
  font-size: 0.825rem;
  color: var(--text-secondary);
  margin-top: 0.25rem;
}

.showcase-badge {
  font-size: 0.75rem;
  color: #a5b4fc;
  background: rgba(99, 102, 241, 0.12);
  border: 1px solid rgba(99, 102, 241, 0.25);
  padding: 4px 10px;
  border-radius: 20px;
}

.showcase-grid {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1.25rem;
}

@media (min-width: 640px) {
  .showcase-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .showcase-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.showcase-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--card-border);
  border-radius: 14px;
  transition: all 0.25s ease;
}

.showcase-card:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.scenario-tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 6px;
  background: rgba(168, 85, 247, 0.15);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

.usage-count {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.card-content {
  margin-bottom: 1rem;
  flex: 1;
}

.item-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.4rem;
}

.item-prompt {
  font-size: 0.825rem;
  color: var(--text-secondary);
  line-height: 1.45;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-style: italic;
}

.card-action {
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.04);
}

.apply-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 0.5rem 1rem;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 8px;
  color: #a5b4fc;
  font-size: 0.825rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.showcase-card:hover .apply-btn {
  background: var(--primary-gradient);
  border-color: transparent;
  color: white;
}

.arrow-icon {
  width: 14px;
  height: 14px;
  transition: transform 0.2s ease;
}

.apply-btn:hover .arrow-icon {
  transform: translateX(3px);
}
</style>
