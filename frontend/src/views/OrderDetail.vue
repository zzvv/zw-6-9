<template>
  <div>
    <el-page-header @back="goBack" content="订单详情" />
    <div v-loading="loading" style="margin-top: 20px;">
      <el-row :gutter="20">
        <el-col :span="14">
          <el-card shadow="hover">
            <template #header>
              <div class="card-header">
                <span>基本信息</span>
                <el-tag :type="statusType(order.status)" size="large">{{ statusLabel(order.status) }}</el-tag>
              </div>
            </template>
            <el-descriptions :column="2" border>
              <el-descriptions-item label="订单号">{{ order.order_no }}</el-descriptions-item>
              <el-descriptions-item label="服务项目">{{ order.service_name }}</el-descriptions-item>
              <el-descriptions-item label="客户">{{ order.customer_name }}</el-descriptions-item>
              <el-descriptions-item label="服务人员">{{ order.worker_name || '暂未分配' }}</el-descriptions-item>
              <el-descriptions-item label="联系人">{{ order.contact_name }}</el-descriptions-item>
              <el-descriptions-item label="联系电话">{{ order.contact_phone }}</el-descriptions-item>
              <el-descriptions-item label="服务地址" :span="2">{{ order.address }}</el-descriptions-item>
              <el-descriptions-item label="服务时间">{{ formatDate(order.service_date) }}</el-descriptions-item>
              <el-descriptions-item label="订单金额">¥{{ order.total_amount }}</el-descriptions-item>
              <el-descriptions-item label="下单时间" :span="2">{{ formatDate(order.created_at) }}</el-descriptions-item>
              <el-descriptions-item label="客户备注" :span="2">{{ order.remark || '无' }}</el-descriptions-item>
            </el-descriptions>
          </el-card>

          <el-card v-if="order.rating" shadow="hover" style="margin-top: 20px;">
            <template #header>
              <span>客户评价</span>
            </template>
            <div class="review">
              <el-rate v-model="order.rating" disabled />
              <p v-if="order.review" class="review-content">{{ order.review }}</p>
            </div>
          </el-card>
        </el-col>

        <el-col :span="10">
          <el-card shadow="hover">
            <template #header>
              <span>服务进度时间轴</span>
            </template>
            <el-timeline>
              <el-timeline-item
                v-for="(log, index) in timelineItems"
                :key="log.id"
                :timestamp="formatDate(log.created_at)"
                :type="log.type"
                :hollow="index === timelineItems.length - 1"
                size="large"
              >
                <template #dot>
                  <el-icon :size="16">
                    <component :is="log.icon" />
                  </el-icon>
                </template>
                <div class="timeline-item">
                  <div class="timeline-title">
                    <strong>{{ log.title }}</strong>
                  </div>
                  <div class="timeline-operator" v-if="log.operator_name">
                    操作人：{{ log.operator_name }}
                  </div>
                  <div class="timeline-remark" v-if="log.remark">
                    备注：{{ log.remark }}
                  </div>
                </div>
              </el-timeline-item>
            </el-timeline>
          </el-card>
        </el-col>
      </el-row>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, markRaw } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import request from '../../api/request'
import { useUserStore } from '../../stores/user'
import { ElMessage, ElIcon } from 'element-plus'
import {
  ShoppingCart,
  User,
  Check,
  Loading,
  CircleCheck,
  CircleClose,
  Star
} from '@element-plus/icons-vue'

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()
const loading = ref(false)
const order = ref({})

const statusMap = {
  pending: { label: '待分配', type: 'warning', title: '客户下单', icon: markRaw(ShoppingCart) },
  assigned: { label: '已分配', type: 'info', title: '分配工人', icon: markRaw(User) },
  accepted: { label: '已接受', type: 'primary', title: '工人接受', icon: markRaw(Check) },
  in_service: { label: '服务中', type: '', title: '开始服务', icon: markRaw(Loading) },
  completed: { label: '已完成', type: 'success', title: '服务完成', icon: markRaw(CircleCheck) },
  cancelled: { label: '已取消', type: 'danger', title: '订单取消', icon: markRaw(CircleClose) },
  reviewed: { label: '已评价', type: 'success', title: '客户评价', icon: markRaw(Star) }
}

const timelineItems = computed(() => {
  const logs = order.value.status_logs || []
  return logs.map(log => {
    const info = statusMap[log.status] || { title: log.status, type: 'info', icon: markRaw(CircleCheck) }
    return {
      ...log,
      title: info.title,
      type: info.type,
      icon: info.icon
    }
  })
})

function statusType(s) {
  return statusMap[s]?.type || 'info'
}
function statusLabel(s) {
  return statusMap[s]?.label || s
}
function formatDate(d) {
  if (!d) return ''
  const date = new Date(d)
  const pad = n => n.toString().padStart(2, '0')
  return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())} ${pad(date.getHours())}:${pad(date.getMinutes())}:${pad(date.getSeconds())}`
}
function goBack() {
  router.back()
}

async function loadOrder() {
  loading.value = true
  try {
    const id = route.params.id
    const role = userStore.user?.role
    let url = `/orders/${id}`
    if (role === 'admin') {
      url = `/admin/orders/${id}`
    }
    order.value = await request.get(url)
  } catch (e) {
    ElMessage.error('加载订单详情失败')
  } finally {
    loading.value = false
  }
}

onMounted(loadOrder)
</script>

<style scoped>
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.timeline-item {
  padding: 4px 0;
}
.timeline-title {
  font-size: 14px;
  margin-bottom: 4px;
}
.timeline-operator {
  font-size: 12px;
  color: #606266;
  margin-bottom: 2px;
}
.timeline-remark {
  font-size: 12px;
  color: #909399;
}
.review {
  padding: 10px 0;
}
.review-content {
  margin-top: 10px;
  color: #606266;
  line-height: 1.6;
}
</style>
