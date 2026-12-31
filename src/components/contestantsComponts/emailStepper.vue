<template>
  <v-container class="py-4">
    <v-card class="d-flex flex-column" :style="{ maxHeight: stepperHeight }">
      <v-card-title
        class="d-flex align-center bg-primary text-white py-3 flex-shrink-0"
      >
        <v-icon icon="mdi-email-outline" class="mr-2"></v-icon>
        <span>撰寫電子郵件</span>
      </v-card-title>

      <div class="flex-grow-1 overflow-y-auto">
        <v-stepper v-model="step" flat>
          <v-stepper-header>
            <v-stepper-item
              title="撰寫郵件"
              :value="1"
              :complete="step > 1"
            ></v-stepper-item>
            <v-divider></v-divider>
            <v-stepper-item
              title="信件預覽"
              :value="2"
              :complete="step > 2"
            ></v-stepper-item>
            <v-divider></v-divider>
            <v-stepper-item
              title="確認寄出"
              :value="3"
              :complete="isSubmitted"
            ></v-stepper-item>
          </v-stepper-header>

          <!-- 步驟內容區 -->
          <v-stepper-window>
            <!-- 第一步：郵件主旨與信件內文 -->
            <v-stepper-window-item :value="1">
              <v-form ref="step1Form" @submit.prevent>
                <div class="text-subtitle-1 font-weight-bold mb-1">
                  郵件主旨 <span class="text-error">*</span>
                </div>
                <v-text-field
                  v-model="formData.subject"
                  placeholder="請輸入信件主旨..."
                  variant="outlined"
                  density="comfortable"
                  :rules="subjectRules"
                ></v-text-field>

                <div class="text-subtitle-1 font-weight-bold mt-3 mb-1">
                  信件內容 <span class="text-error">*</span>
                </div>
                <v-input :model-value="formData.content" :rules="contentRules">
                  <div class="w-100">
                    <VuetifyProEditor v-model="formData.content" />
                  </div>
                </v-input>
              </v-form>
            </v-stepper-window-item>

            <!-- 第二步：預覽郵件主旨與信件內文 -->
            <v-stepper-window-item :value="2">
              <v-alert
                type="info"
                variant="tonal"
                density="compact"
                class="mb-4"
              >
                寄出前請再次確認信件主旨與排版內容是否正確。
              </v-alert>
              <v-card variant="outlined" class="pa-4">
                <div class="text-caption text-grey">郵件主旨</div>
                <h2 class="text-h5 font-weight-bold mb-3">
                  [{{ globalSystemValue.olympic }}]系統通知信 -
                  {{ formData.subject }}
                </h2>
                <v-divider class="mb-3"></v-divider>
                <div class="text-caption text-grey mb-2">信件內容預覽</div>
                <div
                  v-if="
                    (mailSelect === 'final' && scoreTarget === 'teacher') ||
                    mailSelect === 'teacher'
                  "
                  style="
                    min-height: 120px;
                    line-height: 1.6;
                    white-space: pre-wrap;
                  "
                  v-html="
                    formData.content + listData + systemWord + assistantData
                  "
                ></div>
                <div
                  v-else
                  style="
                    min-height: 120px;
                    line-height: 1.6;
                    white-space: pre-wrap;
                  "
                  v-html="formData.content + systemWord + assistantData"
                ></div>
              </v-card>
            </v-stepper-window-item>

            <!-- 第三步：確認寄出與完成畫面 -->
            <v-stepper-window-item :value="3">
              <div class="text-center py-8">
                <template v-if="!isSubmitted">
                  <v-icon
                    icon="mdi-email-fast-outline"
                    size="64"
                    color="primary"
                    class="mb-3"
                  ></v-icon>
                  <h3 class="text-h6 mb-2">準備好寄出這封郵件了嗎？</h3>
                  <p class="text-body-2 text-grey-darken-1">
                    點擊下方「確認寄出」按鈕，系統將立即發送此封電子郵件。
                  </p>
                </template>
                <template v-else>
                  <v-icon
                    icon="mdi-email-check"
                    size="64"
                    color="success"
                    class="mb-3"
                  ></v-icon>
                  <h3 class="text-h6 text-success mb-2">郵件已成功寄出！</h3>
                  <p class="text-body-2 text-grey-darken-1 mb-4">
                    信件主旨：{{ formData.subject }}
                  </p>
                </template>
              </div>
            </v-stepper-window-item>
          </v-stepper-window>
        </v-stepper>
      </div>

      <!-- 底部按鈕區 -->
      <v-divider></v-divider>
      <v-card-actions class="pa-4 flex-shrink-0 bg-white">
        <v-spacer></v-spacer>
        <!-- 未寄出前顯示操作按鈕 -->
        <template v-if="!isSubmitted">
          <v-btn
            variant="outlined"
            class="mr-2"
            :disabled="step === 1 || isSubmitting"
            @click="step--"
          >
            上一步
          </v-btn>
          <v-btn
            v-if="step < 3"
            color="primary"
            variant="flat"
            :disabled="isNextDisabled || disabled"
            @click="handleNext"
          >
            下一步
          </v-btn>
          <v-btn
            v-else
            color="success"
            variant="flat"
            :loading="isSubmitting"
            prepend-icon="mdi-send"
            @click="submitData"
          >
            確認寄出
          </v-btn>
        </template>

        <!-- 寄出後顯示關閉按鈕 -->
        <template v-else>
          <v-btn
            color="primary"
            variant="flat"
            prepend-icon="mdi-close"
            @click="handleClose"
          >
            關閉
          </v-btn>
        </template>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script>
import VuetifyProEditor from "../utilsComponets/textEditor.vue";

export default {
  name: "EmailStepper",
  components: {
    VuetifyProEditor,
  },

  emits: ["getEmailContent", "close"],
  data() {
    return {
      step: 1,
      isSubmitting: false,
      isSubmitted: false,
      systemWord:
        "<br><br><font color=#2929b7>此信件為系統自動發送，請勿直接回覆。<br>若有任何問題請與以下奧林匹亞承辦人員聯繫。謝謝！</font>",
      formData: {
        subject: "",
        content: "",
      },
      subjectRules: [(v) => !!v?.trim() || "請輸入郵件主旨"],
      contentRules: [(v) => !this.isContentEmpty(v) || "請輸入信件內容"],
      assistantData: "",
      listData: "",
    };
  },
  props: {
    stepperHeight: "",
    mailSelect: "",
    scoreTarget: {
      type: String,
      default: "",
    },
    disabled: {
      type: Boolean,
      default: false,
    },
  },
  watch: {
    mailSelect: {
      immediate: true,
      handler(newVal) {
        let olympicTitle = this.globalSystemTool.getOlyAllName(
          this.globalSystemValue.olympic,
        );

        if (newVal === "query") {
          this.formData.subject = olympicTitle + "成績通知";
          this.formData.content =
            '<p style="font-size: 16px; text-align: left;">您好</p><p style="font-size: 16px; text-align: left;">附件檔案為您的成績通知</p>';
        } else if (newVal === "final") {
          this.formData.subject = olympicTitle + "參賽證明";
          this.formData.content =
            '<p style="font-size: 16px; text-align: left;">同學 您好</p><p style="font-size: 16px; text-align: left;">附件檔案為您的參賽證明</p>';
        } else if (newVal === "teacher") {
          let pStyle =
            "font-family: 'Microsoft JhengHei', 'PingFang TC', Arial, sans-serif; font-size: 16px; font-weight: bold; color: #2c3e50; text-align: left; margin: 20px 0 10px 0;";
          let wrapperStyle =
            "width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; margin: 8px 0 16px 0; border-radius: 6px; border: 1px solid #e0e0e0;";
          let tableStyle =
            "width: 100%; min-width: 650px; border-collapse: collapse; font-family: 'Microsoft JhengHei', 'PingFang TC', Arial, sans-serif; font-size: 14px; color: #333333;";
          let thStyle =
            "background-color: #2c3e50; color: #ffffff; font-weight: bold; padding: 12px 10px; border-bottom: 2px solid #1a252f; border-right: 1px solid #34495e; text-align: center; white-space: nowrap;";

          this.listData =
            "<br>" +
            "<p style='" +
            pStyle +
            "'>以下為本次選拔考生詳細應試資料：</p>" +
            "<div style='" +
            wrapperStyle +
            "'>" +
            "<table style='" +
            tableStyle +
            "'>" +
            "<thead><tr>" +
            "<th scope='col' style='" +
            thStyle +
            "'>姓名</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>識別碼</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>年級</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>應試號碼</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>考區</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>考場</th>" +
            "<th scope='col' style='" +
            thStyle +
            " border-right: none;'>座號</th>" +
            "</tr></thead>" +
            "<tbody>" +
            "</tbody>" +
            "</table>" +
            "</div>";

          this.formData.subject = olympicTitle + "考試通知總表";
          this.formData.content =
            '<p style="font-size: 16px; text-align: left;">老師 您好</p><p style="font-size: 16px; text-align: left;">貴校考試通知總表資料如下</p>';
        } else {
          this.formData.subject = "考生通知單";
          this.formData.content =
            '<p style="font-size: 16px; text-align: left;">您好</p><p style="font-size: 16px; text-align: left;"><span style="color: rgb(0, 0, 0);">附件檔案為您此次參加的考生通知單</span></p><p style="font-size: 16px; text-align: left;"><span style="color: rgb(0, 0, 0);">請詳閱附件檔</span><span style="color: rgb(233, 30, 99);">「應考須知」</span></p>';
        }
      },
    },

    scoreTarget: {
      immediate: true,
      handler(newVal) {
        let olympicTitle = this.globalSystemTool.getOlyAllName(
          this.globalSystemValue.olympic,
        );

        if (this.mailSelect === "final" && newVal === "teacher") {
          let pStyle =
            "font-family: 'Microsoft JhengHei', 'PingFang TC', Arial, sans-serif; font-size: 16px; font-weight: bold; color: #2c3e50; text-align: left; margin: 20px 0 10px 0;";
          let wrapperStyle =
            "width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; margin: 8px 0 16px 0; border-radius: 6px; border: 1px solid #e0e0e0;";
          let tableStyle =
            "width: 100%; min-width: 550px; border-collapse: collapse; font-family: 'Microsoft JhengHei', 'PingFang TC', Arial, sans-serif; font-size: 14px; color: #333333;";
          let thStyle =
            "background-color: #2c3e50; color: #ffffff; font-weight: bold; padding: 12px 10px; border-bottom: 2px solid #1a252f; border-right: 1px solid #34495e; text-align: center; white-space: nowrap;";

          this.listData =
            "<br>" +
            "<p style='" +
            pStyle +
            "'>以下為本次選拔考生成績資料：</p>" +
            "<div style='" +
            wrapperStyle +
            "'>" +
            "<table style='" +
            tableStyle +
            "'>" +
            "<thead><tr>" +
            "<th scope='col' style='" +
            thStyle +
            "'>准考證號碼</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>姓名</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>年級</th>" +
            "<th scope='col' style='" +
            thStyle +
            "'>學校</th>" +
            "<th scope='col' style='" +
            thStyle +
            " border-right: none;'>總分</th>" +
            "</tr></thead>" +
            "<tbody>" +
            "</tbody>" +
            "</table>" +
            "</div>";

          this.formData.subject = olympicTitle + "成績單總表";
          this.formData.content =
            '<p style="font-size: 16px; text-align: left;">老師 您好</p><p style="font-size: 16px; text-align: left;">貴校成績單總表資料如下</p>';
        } else if (this.mailSelect === "final" && newVal === "student") {
          this.formData.subject = olympicTitle + "參賽證明";
          this.formData.content =
            '<p style="font-size: 16px; text-align: left;">同學 您好</p><p style="font-size: 16px; text-align: left;">附件檔案為您的參賽證明</p>';
        }
      },
    },
  },
  computed: {
    isNextDisabled() {
      if (this.step === 1) {
        const hasSubject = !!this.formData.subject?.trim();
        const hasContent = !this.isContentEmpty(this.formData.content);
        return !(hasSubject && hasContent);
      }
      return false;
    },
  },
  methods: {
    isContentEmpty(htmlString) {
      if (!htmlString) return true;
      const plainText = htmlString.replace(/<[^>]*>/g, "").trim();
      return plainText.length === 0;
    },
    async handleNext() {
      if (this.step === 1) {
        const { valid } = await this.$refs.step1Form.validate();
        if (!valid) return;
      }
      this.step++;
    },
    async submitData() {
      this.isSubmitting = true;
      try {
        await new Promise((resolve) => setTimeout(resolve, 1000));
        const emailPayload = {
          subject:
            "[" +
            this.globalSystemValue.olympic +
            "]系統通知信 - " +
            this.formData.subject,
          content: this.formData.content,
        };
        this.$emit("getEmailContent", emailPayload);
        this.isSubmitted = true;
      } catch (error) {
        // console.error("郵件寄出失敗：", error);
      } finally {
        this.isSubmitting = false;
      }
    },

    handleClose() {
      this.step = 1;
      this.isSubmitted = false;
      // this.formData.subject = "";
      // this.formData.content = "";

      this.$emit("close");
    },
    async getAssistantData(value) {
      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.olympic = this.globalSystemValue.olympic;
      await this.axios
        .post(this.systemENV.APISERVERURL + "/getAssistantData", data)
        .then((response) => {
          if (response.data.code === 200) {
            this.assistantData = "<br><br><br>" + response.data.resultData;
          } else {
            this.globalSystemTool.removeLocalStorage();
          }
        })
        .catch(function (error) {
          // console.log(error);
        });
    },
  },
  async mounted() {
    await this.getAssistantData();
  },
};
</script>
