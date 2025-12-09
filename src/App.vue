<template>
  <el-config-provider :locale="zhCn">
    <div class="app-container">

      <!-- 内容区域 -->
      <div class="content-body">
        <div class="view-section animate-fade">
          <el-card class="box-card form-card" shadow="hover">
            <template #header>
              <div class="card-header">
                <span>预约挂号</span>
              </div>
            </template>
            
            <el-form :model="form" label-position="top" size="large">
              
              <!-- 姓名选择：支持搜索 -->
              <el-form-item label="选择姓名">
                <el-select 
                  v-model="form.userId" 
                  filterable 
                  clearable
                  placeholder="请输入或选择姓名" 
                  class="full-width"
                  @change="onUserSelect"
                  no-match-text="未找到该人员"
                  no-data-text="正在加载人员列表..."
                >
                  <el-option
                    v-for="user in userlist"
                    :key="user.userid"
                    :label="user.name"
                    :value="user.userid"
                  >
                    <div class="custom-option">
                      <span class="option-name">{{ user.name }}</span>
                      <span class="option-dept">{{ user.department_name }}</span>
                    </div>
                  </el-option>
                </el-select>
              </el-form-item>

              <!-- 时间选择：智能限制 + 快捷选项 -->
              <el-form-item label="预约时间">
                <el-date-picker
                  v-model="form.bookTime"
                  type="datetime"
                  placeholder="选择日期和时间"
                  :disabled-date="disabledDate"
                  format="YYYY-MM-DD HH:mm"
                  class="full-width"
                  placement="center"
                  :default-time="defaultTime"
                />
              </el-form-item>

              <el-button 
                type="primary" 
                round 
                class="submit-btn" 
                @click="submitAppointment"
                :loading="submitting"
                :disabled="!form.userId || !form.bookTime"
              >
                确认预约
              </el-button>

            </el-form>
          </el-card>

          <!-- <div class="tips">
            <p><el-icon><InfoFilled /></el-icon> 数据将安全存储在本地数据库中</p>
            <p><el-icon><Clock /></el-icon> 请务必选择真实姓名以便叫号</p>
          </div> -->
        </div>
      </div>
    </div>
  </el-config-provider>
</template>

<script setup>
/**
 * 依赖引入
 */
import {
  gettoken,
  getDepartmentList,
  getUserListByDepartmentId,
  messageSend
} from "@/api/wecom"; // 确保这些 API 路径在你的项目中存在

import { InfoFilled, Clock } from '@element-plus/icons-vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { ref, reactive, computed, onMounted } from "vue";
import moment from "moment";
import "moment/dist/locale/zh-cn"; // 引入中文包
import Cookies from "js-cookie";
import { ElConfigProvider } from 'element-plus'
import zhCn from 'element-plus/es/locale/lang/zh-cn'
import { createAppointment, getAppointmentList } from "@/api/appointment"; 

// 初始化 Moment 语言
moment.locale('zh-cn');

// --- 响应式数据 ---
const currentView = ref('patient');
const userlist = ref([]);
const appointmentList = ref([]); // 医生端列表数据
const submitting = ref(false);

const form = reactive({
  userId: '',
  userName: '',
  departmentName: '',
  bookTime: null 
});

// --- Element Plus 配置 ---

// 2. 禁止选择过去时间 (当前时间之前)
const disabledDate = (time) => {
  return time.getTime() < Date.now() - 8.64e7; // 简单禁用昨天以前
};

// 3. 默认时间选择
const defaultTime = new Date(2000, 1, 1, 9, 0, 0);

// --- 核心逻辑 ---

// 初始化加载
onMounted(() => {
  fetchWecomData();
  // 也可以在这里预加载一次数据，但通常切换到医生视图再加载更省资源
});

// 切换视图逻辑
const switchView = (viewName) => {
  currentView.value = viewName;
  if (viewName === 'doctor') {
    refreshDoctorList();
  }
};

// 1. 获取企业微信人员数据
const fetchWecomData = async () => {
  try {
    const res = await gettoken();
    if (res.access_token) {
      Cookies.set("wx_access_token", res.access_token);

      const dep_res = await getDepartmentList(res.access_token);
      if (dep_res.department?.length > 0) {
        const promises = dep_res.department.map(async (item) => {
          const result = await getUserListByDepartmentId(item.id, res.access_token);
          return (result.userlist || []).map((user) => ({
            ...user,
            department_name: item.name
          }));
        });
        const results = await Promise.all(promises);
        const allUsers = results.flat();
        // 根据 userid 去重
        userlist.value = [...new Map(allUsers.map((user) => [user.userid, user])).values()];
      }
    }
  } catch (error) {
    console.error("API Error:", error);
    ElMessage.warning('无法获取人员列表，请检查网络');
  }
};

// 下拉框选中人员
const onUserSelect = (val) => {
  const user = userlist.value.find(u => u.userid === val);
  if (user) {
    form.userName = user.name;
    form.departmentName = user.department_name;
  }
};

// 2. 提交预约
const submitAppointment = async () => {
  
  if (!form.userId || !form.bookTime) return;
  const timeStr = moment(form.bookTime).format('YYYY-MM-DD HH:mm');
  
  ElMessageBox.confirm(
    `确认预约 ${timeStr} 吗？`,
    '确认预约',
    {
      confirmButtonText: '确认',
      cancelButtonText: '取消',
      type: 'primary',
      center: true
    }
  ).then(() => {
    
  submitting.value = true;
  
  try {
    const payload = {
      userId: form.userId,
      userName: form.userName,
      departmentName: form.departmentName,
      bookTime: moment(form.bookTime).format('YYYY-MM-DD HH:mm:ss')
    };
    
    // === 变化在这里 ===
    createAppointment(payload).then(res => { 
      const timeStr = moment(res.bookTime).format('YYYY-MM-DD HH:mm');
      ElMessageBox.alert(
        `<div>预约人：${res.userName}</div>
        <div>预约时间：${timeStr}</div>`, 
        '预约成功',
        {
          confirmButtonText: '确认',
          type: 'success',
          center: true,
          dangerouslyUseHTMLString: true
        }
      )
      sendWecomMessage(res)
    }).catch(error => {
      ElMessage.warning(error.response.data.detail);
    });
    
  } catch (error) {
    console.error(error);
  } finally {
    submitting.value = false;
    }
  
  }).catch(() => {});

};

// 模拟发送接口
const sendWecomMessage = async (patient) => {
  const access_token = Cookies.get("wx_access_token");
  const timeStr = moment(patient.bookTime).format('YYYY-MM-DD HH:mm');
  const res = await messageSend(access_token, patient.userId, patient.userName, timeStr)
  if(res.errmsg === 'ok'){
    ElMessage.success(`预约信息已发送，请前往企业微信查收`);
  } else {
    ElMessage.error(`预约信息发送失败，请检查网络或重试`);
  }
};

// 3. 读取预约 -> 从 IndexedDB 查询
const refreshDoctorList = async () => {
  try {
    // === 变化在这里 ===
    const res = await getAppointmentList();
    // 根据你的 request 封装，res 可能是直接的数据列表，也可能是 res.data
    // 假设 res 就是后端返回的 list
    appointmentList.value = res; 
  } catch (error) {
    console.error(error);
  }
};

// 判断是否是明天及以后 (用于样式高亮)
const isFutureDate = (isoTime) => {
  return moment(isoTime).isAfter(moment().endOf('day'));
};

// 智能时间显示格式化
const formatTimeDisplay = (isoTime) => {
  const m = moment(isoTime);
  // 如果是明天及以后，显示 "明天 09:00" 或 "12-05 09:00"
  if (isFutureDate(isoTime)) {
    return m.calendar(null, {
      nextDay: '[明天] HH:mm',
      nextWeek: 'MM-DD HH:mm',
      sameElse: 'MM-DD HH:mm'
    });
  }
  // 否则只显示时间 "14:30"
  return m.format('HH:mm');
};

</script>

<style>
/* 字体引入 (保持你原有的配置) */
@font-face {
  font-family: "FZLTHK";
  src: url("@/assets/fonts/FZLTHK.woff2") format("woff2");
}
@font-face {
  font-family: "FZLTCHK";
  src: url("@/assets/fonts/FZLTCHK.woff2") format("woff2");
}

body {
  margin: 0;
  font-family: "FZLTHK", sans-serif;
  -webkit-tap-highlight-color: transparent; /* 移除移动端点击高亮 */
}
</style>

<style scoped>
.app-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  box-sizing: border-box;
  background-color: #f5f7fa; /* 可选：背景色 */
}

.content-body {
  width: 100%;
  max-width: 500px; /* 限制最大宽度 */
}

/* 通用 Helper */
.full-width {
  width: 100% !important;
}
.animate-fade {
  width: 100%;
  animation: fadeIn 0.4s ease-out;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

/* 1. 患者端样式 */
.form-card {
  border-radius: 12px;
  border: none;
}
.card-header {
  text-align: center;
  font-size: 18px;
  font-weight: bold;
  color: #303133;
}
.custom-option {
  display: flex;
  justify-content: space-between;
  width: 100%;
}
.option-name { font-size: 15px; color: #333; }
.option-dept { font-size: 12px; color: #999; }

.submit-btn {
  width: 100%;
  height: 48px;
  font-size: 16px;
  font-weight: bold;
  margin-top: 15px;
  box-shadow: 0 4px 10px rgba(64, 158, 255, 0.3);
}

.tips {
  margin-top: 25px;
  padding: 0 10px;
}
.tips p {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: #909399;
  margin: 8px 0;
}

/* 2. 医生端样式 */
.header-status {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}
.header-status h3 {
  margin: 0;
  font-size: 18px;
  color: #303133;
}

.patient-item-card {
  background: #fff;
  border-radius: 12px;
  padding: 16px;
  margin-bottom: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  cursor: pointer;
  transition: transform 0.1s, background-color 0.2s;
  border-left: 4px solid transparent;
}
.patient-item-card:active {
  transform: scale(0.99);
  background-color: #f0f7ff;
}
/* 今天的预约左侧无特殊，未来的预约左侧加个颜色条区分 */
.patient-item-card:has(.is-future) {
  border-left-color: #e6a23c;
}

.p-left {
  display: flex;
  align-items: center;
  gap: 15px;
}
.p-num {
  font-family: "FZLTCHK", sans-serif;
  font-size: 24px;
  color: #409EFF;
  min-width: 32px;
  text-align: center;
}
.p-info .p-name {
  font-size: 17px;
  font-weight: bold;
  color: #333;
  margin-bottom: 5px;
}

.p-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8px;
}
.p-time {
  font-size: 14px;
  color: #409EFF;
  background: #ecf5ff;
  padding: 2px 8px;
  border-radius: 4px;
  font-weight: 500;
}
.p-time.is-future {
  color: #e6a23c;
  background: #fdf6ec;
}

.debug-bar {
  text-align: center;
  margin-top: 30px;
  opacity: 0.6;
}

@media screen and (min-width: 1025px) {
  .content-body {
    zoom:0.4;
  }
}

</style>

<style>
@media screen and (min-width: 1025px) {
  .el-select-dropdown, .el-picker-panel{
    zoom: 0.4;
    width: 100%;
  }
}

.el-popper__arrow{
  display: none;
}
</style>



