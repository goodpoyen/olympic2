<template>
  <v-card v-if="globalSystemValue.system === 'science'">
    <v-card-title
      v-if="pupTitleShow === '1'"
      style="background-color: #2d5bff; height: 48px"
    >
      <v-icon
        large
        style="
          font-size: 23px;
          font-weight: bold;
          color: white;
          margin-right: 7px;
        "
      >
        {{ pupTitleIcon }}
      </v-icon>
      <span
        class=""
        style="font-size: 18px !important; font-weight: bold; color: white"
        >{{ pupTitle }}</span
      >
    </v-card-title>
    <v-card-text style="font-size: 20px; font-weight: bold">
      <div v-html="pupText"></div>
      <div
        v-if="
          (scheduleType === 5 || scheduleType === 6) &&
          (sendMailtype === 'score' || sendMailtype === 'multiScore')
        "
      >
        <v-text-field
          v-model="scoreSubject"
          label="請填寫信件主旨： "
          variant="underlined"
          style="width: 80%"
        ></v-text-field>
      </div>
    </v-card-text>
    <v-card-actions>
      <v-spacer></v-spacer>
      <v-btn
        color="darken-1"
        text
        @click="closeDialog()"
        style="font-weight: bold; font-size: 17px"
        >取消</v-btn
      >
      <v-btn
        color="blue darken-1"
        text
        @click="controllerSnedMailConfirm()"
        :disabled="
          (scheduleType === 5 || scheduleType === 6) &&
          (sendMailtype === 'score' || sendMailtype === 'multiScore') &&
          scoreSubject === ''
        "
        style="color: #2d5bff; font-weight: bold; font-size: 17px"
        >確定</v-btn
      >
    </v-card-actions>
    <v-overlay v-model="sendShow" class="align-center justify-center">
      <v-progress-circular indeterminate color="primary" :size="60">
      </v-progress-circular>
    </v-overlay>
  </v-card>
  <v-card
    v-if="globalSystemValue.system === 'olympic'"
    elevation="3"
    rounded="lg"
    max-height="80vh"
    class="d-flex flex-column overflow-hidden"
  >
    <v-card-title
      v-if="pupTitleShow === '1'"
      style="background-color: #2d5bff; height: 48px"
    >
      <v-icon
        large
        style="
          font-size: 23px;
          font-weight: bold;
          color: white;
          margin-right: 7px;
        "
      >
        {{ pupTitleIcon }}
      </v-icon>
      <span
        class=""
        style="font-size: 18px !important; font-weight: bold; color: white"
        >{{ pupTitle }}</span
      >
    </v-card-title>

    <v-card-text class="pa-6 overflow-y-auto custom-scrollbar">
      <div
        v-if="sendMailtype === 'score' || sendMailtype === 'multiScore'"
        class="text-subtitle-1 font-weight-bold text-grey-darken-3 mb-2"
      >
        發送資料選擇
      </div>

      <v-sheet
        v-if="sendMailtype === 'score' || sendMailtype === 'multiScore'"
        color="grey-lighten-4"
        rounded="md"
        class="pa-3 mb-4 border"
      >
        <v-radio-group v-model="mailSelect" inline hide-details color="#0046fe">
          <v-radio
            label="成績單 (成績複查使用)"
            value="query"
            class="mr-6 font-weight-medium"
          />
          <v-radio
            label="參賽證明 (最終結果使用)"
            value="final"
            class="font-weight-medium"
          />
        </v-radio-group>
      </v-sheet>

      <v-divider class="mb-5" />

      <email-stepper
        :mailSelect="mailSelect"
        :stepperHeight="stepperHeight"
        @getEmailContent="getEmailContent"
      ></email-stepper>
    </v-card-text>
    <v-card-actions>
      <v-spacer></v-spacer>
      <v-btn
        color="darken-1"
        text
        @click="closeDialog()"
        style="font-weight: bold; font-size: 17px"
        >取消</v-btn
      >
    </v-card-actions>
  </v-card>
</template>
<script>
import emailStepper from "./emailStepper.vue";

export default {
  data: () => ({
    sendShow: false,
    scoreSubject: "",
    emailPayload: { subject: "", content: "" },
    stepperHeight: "100%",
    mailSelect: "",
  }),

  props: {
    id: "",
    sendMailpup: false,
    scheduleType: 0,
    sendMailtype: "",
    pupTitle: "",
    pupTitleShow: "",
    pupTitleIcon: "",
    pupText: "",
    target: "",
    sendType: "",
    tempItem: {},
    multiSelect: {
      type: Array,
      default: () => [],
    },
    selected: {
      type: Array,
      default: () => [],
    },
  },

  components: { emailStepper },

  emits: [
    "closeSendMailpup",
    "setDesserts",
    "chagneSendMailContent",
    "closeSendMultiMail",
  ],

  watch: {},

  methods: {
    async controllerSnedMailConfirm() {
      if (this.sendMailtype === "exam") {
        console.log(88413);
        await this.sendExamCodeMail();
      } else if (this.sendMailtype === "score") {
        await this.sendScroeMail();
      } else if (this.sendMailtype === "multiExam") {
        this.sendMultiExamCodeMail();
      } else if (this.sendMailtype === "multiScore") {
        this.sendMultiScroeMail();
      } else {
        this.closeDialog();
      }
    },

    async sendExamCodeMail() {
      this.sendShow = true;
      await this.tokenService.renewLT();

      this.sendShow = false;

      this.chagneSendMailContent();

      if (this.globalSystemValue.system === "olympic") {
        const data = {};
        data.AT = await this.tokenService.getFastAT();
        data.stId = this.tempItem.stId;
        data.olyId = this.tempItem.olyId;
        data.contestantsIdList = [];
        data.sendMailSelected = "student";
        data.contestantsIdList.push(this.tempItem.contestantsId);
        data.olympic = this.globalSystemValue.olympic;

        data.subject = this.emailPayload.subject;
        data.emailContact = this.emailPayload.content;

        this.tempItem.sendExamNotice = true;

        this.setDesserts();

        await this.axios.post(
          this.systemENV.APISERVERURL + "/sendExamCodeMail",
          data,
        );
      } else {
        const data = {};
        data.AT = await this.tokenService.getFastAT();
        data.stId = this.tempItem.stId;
        data.olyId = this.tempItem.olyId;
        data.contestantsIdList = [];
        data.sendMailSelected = "student";
        data.contestantsIdList.push(this.tempItem.contestantsId);
        data.olympic = this.globalSystemValue.olympic;

        data.subject = "";
        data.emailContact = "";

        this.tempItem.sendExamNotice = true;

        this.setDesserts();

        await this.axios.post(
          this.systemENV.APISERVERURL + "/sendExamCodeMail",
          data,
        );
      }
    },

    async sendScroeMail() {
      this.sendShow = true;
      await this.tokenService.renewLT();

      this.sendShow = false;

      this.chagneSendMailContent();

      if (this.globalSystemValue.system === "olympic") {
        let data = {};
        data.AT = await this.tokenService.getFastAT();
        data.stId = this.tempItem.stId;
        data.olyId = this.tempItem.olyId;
        data.stIdList = [];
        data.stIdList.push(this.tempItem.stId);
        data.olympic = this.globalSystemValue.olympic;
        data.sendMailSelected = this.mailSelect;
        data.scheduleType = this.scheduleType;

        data.subject = this.emailPayload.subject;
        data.emailContact = this.emailPayload.content;

        await this.axios.post(
          this.systemENV.APISERVERURL + "/sendScroeMail",
          data,
        );
      } else {
        let data = {};
        data.AT = await this.tokenService.getFastAT();
        data.sstId = this.tempItem.stId;
        data.olyId = this.tempItem.olyId;
        data.olympic = this.globalSystemValue.olympic;
        data.scheduleType = this.scheduleType;
        data.subject = this.scoreSubject;

        await this.axios.post(
          this.systemENV.APISERVERURL + "/sendScienceScroeMail",
          data,
        );
      }

      this.tempItem.sendExamScoreNoice = true;

      this.setDesserts();
    },

    async sendMultiExamCodeMail() {
      const queueCount = 0;
      const queueIdList = [];
      await this.tokenService.renewLT();

      this.sendShow = false;

      this.chagneSendMailContent();

      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.stId = this.selected[0].stId;
      data.olyId = this.id;
      data.contestantsIdList = [];
      data.sendMailSelected = "student";
      data.olympic = this.globalSystemValue.olympic;

      data.subject = this.emailPayload.subject;
      data.emailContact = this.emailPayload.content;

      this.multiSelect.forEach((item, index) => {
        if (this.scheduleType === 1) {
          data.contestantsIdList.push(item.contestantsId);
        } else if (this.scheduleType === 5 || this.scheduleType === 6) {
          if (item.admission === "1") {
            data.contestantsIdList.push(item.contestantsId);
          }
        }
      });

      this.closeSendMultiMail("exam");

      this.axios.post(this.systemENV.APISERVERURL + "/sendExamCodeMail", data);
    },

    async sendMultiScroeMail() {
      await this.tokenService.renewLT();

      this.chagneSendMailContent();

      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.olympic = this.globalSystemValue.olympic;
      data.stId = this.selected[0].stId;
      data.olyId = this.id;
      data.scheduleType = this.scheduleType;
      data.sendMailSelected = this.mailSelect;
      data.stIdList = [];

      if (this.globalSystemValue.system === "science") {
        data.subject = this.scoreSubject;
      } else {
        data.subject = this.emailPayload.subject;
      }

      data.emailContact = this.emailPayload.content;

      this.selected.forEach((item) => {
        if (this.scheduleType === 1) {
          data.stIdList.push(item.stId);
        } else if (this.scheduleType === 5 || this.scheduleType === 6) {
          if (item.admission === "1") {
            data.stIdList.push(item.stId);
          }
        }
      });

      this.closeSendMultiMail("score");

      this.axios.post(this.systemENV.APISERVERURL + "/sendScroeMail", data);
    },

    closeDialog() {
      this.$emit("closeSendMailpup", false);
    },

    setDesserts() {
      this.$emit("setDesserts", this.tempItem);
    },

    getEmailContent(val) {
      this.emailPayload = val;

      if (this.sendMailtype === "score") {
        this.sendScroeMail();
      } else if (this.sendMailtype === "multiScore") {
        this.sendMultiScroeMail();
      } else if (this.sendMailtype === "exam") {
        this.sendExamCodeMail();
      } else if (this.sendMailtype === "multiExam") {
        this.sendMultiExamCodeMail();
      }
    },

    chagneSendMailContent(title, text, type) {
      let value = {};

      (value.title = "信件發送成功"),
        (value.text = this.target + this.sendType + "已發送"),
        (value.type = "");

      this.$emit("chagneSendMailContent", value);
    },

    closeSendMultiMail(value) {
      this.$emit("closeSendMultiMail", value);
    },
  },
  async mounted() {},
};
</script>
