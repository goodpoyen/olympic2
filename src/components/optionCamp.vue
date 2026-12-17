<template>
  <div>
    <v-card>
      <v-tabs v-model="tab" color="blue accent-4" left>
        <v-tab
          :value="1"
          style="color: black; font-weight: bolder"
          @click="getPersonnelInfo"
          >人員資料</v-tab
        >
        <v-tab
          :value="2"
          style="color: black; font-weight: bolder"
          :disabled="contestantShow"
          @click="getContestantsInfo"
          >選訓成績</v-tab
        >
      </v-tabs>
      <v-tabs-window v-model="tab">
        <v-tabs-window-item v-for="n in 2" :key="n" :value="n">
          <v-container v-if="n == 1" fluid>
            <personnel-info
              :loadList="loadList"
              :desserts="desserts"
              :dessertsTemp="dessertsTemp"
              :editedItem="editedItem"
              :defaultItem="defaultItem"
              :defaultItemShow="defaultItemShow"
              :headers="headers"
              :examCodeExist="examCodeExist"
              :menuType="menuType"
              :officeName="officeName"
              :passCount="passCount"
              :nopassCount="nopassCount"
              :failCount="failCount"
              @updateFilter="updateFilter"
            ></personnel-info>
          </v-container>
          <v-container v-if="n == 2" fluid>
            <contestants
              :desserts="desserts"
              :dessertsTemp="dessertsTemp"
              :headers="headers"
              :scheduleType="scheduleType"
              :itemKey="itemKey"
              :loadList="loadList"
              :examSend="examSend"
              :scoreSend="scoreSend"
              :sendExamNotice="sendExamNotice"
              :sendExamScoreNoice="sendExamScoreNoice"
            ></contestants>
          </v-container>
        </v-tabs-window-item>
      </v-tabs-window>
    </v-card>
  </div>
</template>

<script>
import PersonnelInfo from "./personnelInfo.vue";
import Contestants from "./contestants.vue";
export default {
  data: () => ({
    type: 0,
    desserts: [],
    dessertsTemp: [],
    contestantShow: false,
    loadList: true,
    editedItem: {},
    defaultItem: {},
    defaultItemShow: {},
    headers: [],
    examCodeExist: false,
    menuType: 0,
    officeName: "",
    passCount: 0,
    nopassCount: 0,
    failCount: 0,
    examSend: 0,
    scoreSend: 0,
    sendExamNotice: false,
    sendExamScoreNoice: false,
    tab: null,
    scheduleType: "",
    itemKey: "",
  }),

  components: {
    PersonnelInfo,
    Contestants,
  },

  computed: {
    id() {
      return this.$route.params.id;
    },
  },

  methods: {
    async getPersonnelInfo() {
      await this.tokenService.renewLT();

      this.desserts = [];
      this.dessertsTemp = [];

      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.id = this.id;
      data.olympic = this.globalSystemValue.olympic;

      this.passCount = 0;
      this.nopassCount = 0;
      this.failCount = 0;

      this.loadList = true;
      await this.axios
        .post(this.systemENV.APISERVERURL + "/getPersonnel", data)
        .then((response) => {
          // console.log(response.data);
          if (response.data.code === 200) {
            this.headers = response.data.headers;
            this.desserts = response.data.resultData;
            this.dessertsTemp = response.data.resultData;
            this.officeName = response.data.officeName;
            this.menuType = response.data.menuType;
            this.examCodeExist = response.data.examCodeExist;

            const that = this;
            this.desserts.forEach(function (data) {
              data = that.changeData(data);
              data.emailContent = "";

              if (data.signupStatus === "3") {
                that.passCount++;
              }

              if (data.signupStatus === "1") {
                that.nopassCount++;
              }

              if (data.signupStatus === "2") {
                that.failCount++;
              }
            });

            this.headers.forEach(function (data) {
              if (data.filterName !== undefined) {
                if (
                  data.filterName === "schoolType" &&
                  that.defaultOlympic === "TOIREG"
                ) {
                  data.filterName = "schoolTypeName";
                }
                that.editedItem[data.filterName] = "";
                that.defaultItem[data.filterName] = "";
                that.defaultItemShow[data.filterName] = true;
              }
            });

            this.editedItem.signupStatus = "";
            this.defaultItem.signupStatus = "";
            this.editedItem.emailContent = "";
            this.defaultItem.emailContent = "";
            this.editedItem.sendMail = "2";
            this.defaultItem.sendMail = "2";
            this.defaultItemShow.signupStatus = true;

            this.loadList = false;
          } else {
            this.globalSystemTool.removeLocalStorage();
          }
        })
        .catch(function (error) {
          // console.log(error);
        });
    },

    changeData(data) {
      if (data.signupStatus === "1") {
        data.statusName = "待審核";
      }
      if (data.signupStatus === "3") {
        data.statusName = "已通過";
      }
      if (data.signupStatus === "2") {
        data.statusName = "不通過";
      }
      if (data.signupStatus === "1") {
        data.statusName = "待審核";
      }

      if (data.schoolType === "e") {
        data.schoolTypeName = "國小";
      }
      if (data.schoolType === "j") {
        data.schoolTypeName = "國中";
      }
      if (data.schoolType === "s") {
        data.schoolTypeName = "高中";
      }
      if (data.schoolType === "I") {
        data.schoolTypeName = "國際";
      }

      return data;
    },

    async getContestantsInfo() {
      await this.tokenService.renewLT();

      this.desserts = [];
      this.dessertsTemp = [];
      this.examSend = 0;
      this.scoreSend = 0;

      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.id = this.id;
      data.olympic = this.globalSystemValue.olympic;

      this.loadList = true;
      await this.axios
        .post(this.systemENV.APISERVERURL + "/getContestants", data)
        .then((response) => {
          // console.log(response.data);
          if (response.data.code === 200) {
            this.desserts = response.data.resultData;
            this.dessertsTemp = response.data.resultData;
            this.scheduleType = response.data.scheduleType;

            this.getContestantsScheduleType();
            this.loadList = false;

            const that = this;
            this.desserts.forEach(function (data) {
              data.emailContent = "";

              if (data.sendExamNotice) {
                that.sendExamNotice = true;
                that.examSend++;
              }

              if (data.sendExamScoreNoice) {
                that.sendExamScoreNoice = false;
                that.scoreSend++;
              }
            });
          } else {
            this.globalSystemTool.removeLocalStorage();
          }
        })
        .catch(function (error) {
          // console.log(error);
        });
    },

    updateFilter(value) {
      this.desserts = value;
    },

    async getContestantsScheduleType() {
      if (this.scheduleType === 2) {
        this.itemKey = "stId";
        this.headers = [
          {
            title: "選訓號碼",
            value: "stId",
            filterName: "stId",
            type: "text",
            stId_M: "",
            stId_C: "",
          },
          {
            title: "中文姓名",
            value: "chineseName",
            filterName: "chineseName",
            type: "text",
            chineseName_M: "",
            chineseName_C: "",
          },
          {
            title: "成績",
            value: "score",
            filterName: "score",
            type: "text",
            score_M: "",
            score_C: "",
          },
          {
            title: "PR值",
            value: "pr",
            filterName: "pr",
            type: "text",
            pr_M: "",
            pr_C: "",
          },
          { title: "功能", value: "actions", width: "15%" },
        ];
      } else if (this.scheduleType === 5 || this.scheduleType === 6) {
        this.itemKey = "stId";
        this.headers = [
          {
            title: "學生代碼",
            value: "examOnly",
            filterName: "examOnly",
            type: "text",
            examOnly_M: "",
            examOnly_C: "",
            width: "7%",
          },
          {
            title: "甄選號碼",
            value: "examCode",
            filterName: "examCode",
            type: "text",
            examCode_M: "",
            examCode_C: "",
            width: "8%",
          },
          {
            title: "姓名",
            value: "chineseName",
            filterName: "chineseName",
            type: "text",
            chineseName_M: "",
            chineseName_C: "",
            width: "8%",
          },
          {
            title: "畢業學校",
            value: "schoolNameAll",
            filterName: "schoolNameAll",
            type: "text",
            chineseName_M: "",
            chineseName_C: "",
            width: "14%",
          },
          {
            title: "考區名稱",
            value: "areaName",
            filterName: "areaName",
            type: "text",
            areaName_M: "",
            areaName_C: "",
          },
          {
            title: "考場",
            value: "roomName",
            filterName: "roomName",
            type: "text",
            roomName_M: "",
            roomName_C: "",
          },
          {
            title: "座號",
            value: "seatNumber",
            filterName: "seatNumber",
            type: "text",
            seatNumber_M: "",
            seatNumber_C: "",
            width: "7%",
          },
        ];
        if (this.scheduleType === 5) {
          let temp = {
            title: "晉級結果",
            value: "pass",
            filterName: "pass",
            type: "text",
            pass_M: "",
            pass_C: "",
            width: "8%",
          };
          this.headers.push(temp);
          this.headers.push({ title: "功能", value: "actions", width: "17%" });
        } else {
          let temp = {
            title: "甄選結果",
            value: "pass",
            filterName: "pass",
            type: "text",
            pass_M: "",
            pass_C: "",
            width: "8%",
          };
          this.headers.push(temp);
          this.headers.push({ title: "功能", value: "actions", width: "17%" });
        }
      } else {
        this.itemKey = "examCode";
        this.headers = [
          {
            title: "應試號碼",
            value: "examCode",
            filterName: "examCode",
            type: "text",
            examCode_M: "",
            examCode_C: "",
          },
          {
            title: "中文姓名",
            value: "chineseName",
            filterName: "chineseName",
            type: "text",
            chineseName_M: "",
            chineseName_C: "",
            width: "10%",
          },
          {
            title: "學校",
            value: "schoolNameAll",
            filterName: "schoolNameAll",
            type: "text",
            schoolNameAll_M: "",
            schoolNameAll_C: "",
            width: "15%",
          },
          {
            title: "考區名稱",
            value: "areaName",
            filterName: "areaName",
            type: "text",
            areaName_M: "",
            areaName_C: "",
          },
          {
            title: "考場",
            value: "roomName",
            filterName: "roomName",
            type: "text",
            roomName_M: "",
            roomName_C: "",
          },
          {
            title: "座號",
            value: "seatNumber",
            filterName: "seatNumber",
            type: "text",
            seatNumber_M: "",
            seatNumber_C: "",
            width: "7%",
          },
          {
            title: "成績",
            value: "score",
            filterName: "score",
            type: "text",
            score_M: "",
            score_C: "",
          },
          {
            title: "PR值",
            value: "pr",
            filterName: "pr",
            type: "text",
            pr_M: "",
            pr_C: "",
          },
          { title: "功能", value: "actions", width: "15%" },
        ];
      }
    },
  },

  async mounted() {
    await this.tokenService.renewLT();

    await this.getPersonnelInfo();
  },
};
</script>
