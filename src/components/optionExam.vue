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
          @click="getExamAreaInfo"
          >考區資料
          <v-icon v-if="!areaExist" color="red" class="ms-1" size="large"
            >mdi-alert-octagram-outline</v-icon
          >
        </v-tab>
        <v-tab
          :value="3"
          style="color: black; font-weight: bolder"
          @click="getClassRoomInfo"
          >考場資料</v-tab
        >
        <v-tab
          :value="4"
          style="color: black; font-weight: bolder"
          @click="getContestantsInfo"
          :disabled="contestantShow"
          >應試資料</v-tab
        >
      </v-tabs>
      <v-tabs-window v-model="tab">
        <v-tabs-window-item v-for="n in 4" :key="n" :value="n">
          <v-container v-if="n == 1" fluid>
            <personnel-info
              :loadList="loadList"
              :desserts="desserts"
              :dessertsTemp="dessertsTemp"
              :headers="headers"
              :examCodeExist="examCodeExist"
              :menuType="menuType"
              :officeName="officeName"
              :passCount="passCount"
              :nopassCount="nopassCount"
              :failCount="failCount"
              :quitCount="quitCount"
              @updateFilter="updateFilter"
              @countSignupStatus="countSignupStatus"
            ></personnel-info>
          </v-container>
          <v-container v-if="n == 2" fluid>
            <exam-area
              :loadList="loadList"
              :desserts="desserts"
              :dessertsTemp="dessertsTemp"
              :headers="headers"
              :fixCodeName="fixCodeName"
              @updateFilter="updateFilter"
              @getExamAreaInfo="getExamAreaInfo"
            ></exam-area>
          </v-container>
          <v-container v-if="n == 3" fluid>
            <class-room
              :desserts="desserts"
              :dessertsTemp="dessertsTemp"
              :headers="headers"
              :loadList="loadList"
              :fixCodeName="fixCodeName"
              @updateFilter="updateFilter"
              @getClassRoomInfo="getClassRoomInfo"
            >
            </class-room>
          </v-container>
          <v-container v-if="n == 4" fluid>
            <contestants
              :loadList="loadList"
              :desserts="desserts"
              :dessertsTemp="dessertsTemp"
              :headers="headers"
              :scheduleType="scheduleType"
              :itemKey="itemKey"
              :examSend="examSend"
              :scoreSend="scoreSend"
              :sendExamNotice="sendExamNotice"
              :sendExamScoreNoice="sendExamScoreNoice"
              :teacherNotice="teacherNotice"
              :teacherNoticeByScore="teacherNoticeByScore"
              @updateFilter="updateFilter"
              @updateDesserts="updateDesserts"
              @getTeacherNotice="getTeacherNotice"
              @getTeacherNoticeByScore="getTeacherNoticeByScore"
            ></contestants>
          </v-container>
        </v-tabs-window-item>
      </v-tabs-window>
    </v-card>
  </div>
</template>

<script>
import PersonnelInfo from "./personnelInfo.vue";
import ExamArea from "./examArea.vue";
import ClassRoom from "./classRoom.vue";
import Contestants from "./contestants.vue";

export default {
  data: () => ({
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
    quitCount: 0,
    examSend: 0,
    scoreSend: 0,
    sendExamNotice: false,
    sendExamScoreNoice: false,
    fixCodeName: true,
    tab: null,
    teacherNotice: {},
    teacherNoticeByScore: {},
    scheduleType: 0,
    itemKey: "",
  }),

  components: {
    PersonnelInfo,
    ExamArea,
    ClassRoom,
    Contestants,
  },

  computed: {
    id() {
      return this.$route.params.id;
    },

    areaExist() {
      return this.$store.state.areaExist;
    },
  },

  methods: {
    async getExamAreaInfo() {
      await this.tokenService.renewLT();
      this.checkExamCodeExist(this.id);
      this.fixCodeName = this.$store.state.examCodeStatus;

      this.desserts = [];
      this.dessertsTemp = [];

      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.id = this.id;
      data.mod = this.globalSystemValue.system;
      data.olympic = this.globalSystemValue.olympic;

      this.loadList = true;
      await this.axios
        .post(this.systemENV.APISERVERURL + "/getExamArea", data)
        .then((response) => {
          // console.log(response.data);
          if (response.data.code === 200) {
            response.data.resultData.forEach(function (data) {
              data.defaultNumber = parseInt(data.defaultNumber);
              data.totalSignup = parseInt(data.totalSignup);
            });

            if (response.data.resultData.length <= 0) {
              this.$store.dispatch("areaExist", false);
            } else {
              this.$store.dispatch("areaExist", true);
            }

            this.desserts = response.data.resultData;
            this.dessertsTemp = response.data.resultData;
            this.headers = [
              {
                title: "考區代碼",
                value: "codeName",
                filterName: "codeName",
                type: "text",
                codeName_M: "",
                codeName_C: "",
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
                title: "地址",
                value: "address",
                filterName: "address",
                type: "text",
                address_M: "",
                address_C: "",
              },
              {
                title: "總座位數",
                value: "defaultNumber",
                filterName: "defaultNumber",
                type: "text",
                defaultNumber_M: "",
                defaultNumber_C: "",
              },
              {
                title: "需分配人數",
                value: "totalSignup",
                filterName: "totalSignup",
                type: "text",
                totalSignup_M: "",
                totalSignup_C: "",
              },
              { title: "功能", value: "actions" },
            ];
            this.loadList = false;
          } else {
            this.globalSystemTool.removeLocalStorage();
          }
        })
        .catch(function (error) {
          // console.log(error);
        });
    },

    async getClassRoomInfo() {
      await this.tokenService.renewLT();
      this.checkExamCodeExist(this.id);
      this.fixCodeName = this.$store.state.examCodeStatus;

      this.desserts = [];
      this.dessertsTemp = [];

      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.id = this.id;
      data.olympic = this.globalSystemValue.olympic;

      this.loadList = true;
      await this.axios
        .post(this.systemENV.APISERVERURL + "/getClassRoom", data)
        .then((response) => {
          this.loadList = false;
          // console.log(response.data);
          if (response.data.code === 200) {
            this.desserts = response.data.resultData;
            this.dessertsTemp = response.data.resultData;

            this.headers = [
              {
                title: "考場代碼",
                value: "codeName",
                filterName: "codeName",
                type: "text",
                codeName_M: "",
                codeName_C: "",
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
                title: "考場名稱",
                value: "roomName",
                filterName: "roomName",
                type: "text",
                roomName_M: "",
                roomName_C: "",
              },
              {
                title: "考生總座數",
                value: "defaultNumber",
                filterName: "defaultNumber",
                type: "text",
                defaultNumber_M: "",
                defaultNumber_C: "",
              },
              {
                title: "已安排座位數量",
                value: "total",
                filterName: "total",
                type: "text",
                total_M: "",
                total_C: "",
              },
              { title: "功能", value: "actions" },
            ];

            this.loadList = false;
          } else {
            this.globalSystemTool.removeLocalStorage();
          }
        })
        .catch(function (error) {
          // console.log(error);
        });
    },

    async getContestantsInfo() {
      this.getTeacherNotice(this.id);
      this.getTeacherNoticeByScore(this.id);

      await this.tokenService.renewLT();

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

            this.examSend = 0;
            this.scoreSend = 0;

            const that = this;
            this.desserts.forEach(function (data) {
              data.emailContent = "";

              data.gradeStatus = true;

              if (data.sendExamNotice) {
                that.sendExamNotice = true;
                that.examSend++;
              }

              if (data.sendExamScoreNoice) {
                that.sendExamScoreNoice = true;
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

    async getTeacherNotice(olyId) {
      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.id = olyId;

      await this.axios
        .post(this.systemENV.APISERVERURL + "/getTeacherNoticeByExam", data)
        .then((response) => {
          // console.log(response.data);
          this.teacherNotice = response.data.resultData;
        })
        .catch(function (error) {
          // console.log(error);
        });
    },

    async getTeacherNoticeByScore(olyId) {
      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.id = olyId;

      await this.axios
        .post(this.systemENV.APISERVERURL + "/getTeacherNoticeByScore", data)
        .then((response) => {
          // console.log(response.data);
          this.teacherNoticeByScore = response.data.resultData;
        })
        .catch(function (error) {
          // console.log(error);
        });
    },

    async getPersonnelInfo() {
      await this.tokenService.renewLT();

      this.desserts = [];
      this.dessertsTemp = [];

      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.id = this.id;
      data.olympic = this.globalSystemValue.olympic;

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
            this.$store.dispatch("areaExist", response.data.areaExist);

            this.passCount = 0;
            this.nopassCount = 0;
            this.failCount = 0;
            this.quitCount = 0;

            const that = this;
            this.desserts.forEach(function (data) {
              data = that.changeData(data);
              data.emailContent = "";

              data.gradeStatus = true;

              if (data.signupStatus === "3") {
                that.passCount++;
              }

              if (data.signupStatus === "1") {
                that.nopassCount++;
              }

              if (data.signupStatus === "2") {
                that.failCount++;
              }

              if (data.signupStatus === "4") {
                that.quitCount++;
              }
            });

            this.headers.forEach(function (data) {
              if (data.filterName !== undefined) {
                if (
                  data.filterName === "schoolType" &&
                  that.globalSystemValue.olympic === "TOIREG"
                ) {
                  data.filterName = "schoolTypeName";
                }

                if (data.value === "statusName") {
                  data.width = "8%";
                }
                if (data.value === "chineseName") {
                  data.width = "8%";
                }
                if (data.value === "idCard") {
                  data.width = "8%";
                }
                if (data.value === "schoolName") {
                  data.width = "15%";
                }
                if (data.value === "grade") {
                  data.width = "8%";
                }
                if (data.value === "birthday") {
                  data.width = "8%";
                }
                if (data.value === "email") {
                  data.width = "8%";
                }
                if (data.value === "area") {
                  data.width = "10%";
                }
                if (data.value === "englishName") {
                  data.width = "8%";
                }
                if (data.value === "teacher") {
                  data.width = "8%";
                }
                if (data.value === "remark") {
                  data.width = "10%";
                }
                if (data.value === "actions") {
                  data.width = "10%";
                }
              }
            });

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
      if (data.signupStatus === "4") {
        data.statusName = "放棄報名";
      }

      if (data.createRole === "S") {
        data.createRole = "學校老師報名";
      }

      if (data.createRole === "A") {
        data.createRole = "專任助理新增";
      }

      if (data.createRole === "T") {
        data.createRole = "專任助理新增 (帳號已移除)";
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

    async checkExamCodeExist(olyId) {
      const data = {};
      data.AT = await this.tokenService.getFastAT();
      data.olyId = olyId;

      await this.axios
        .post(this.systemENV.APISERVERURL + "/checkExamCodeExist", data)
        .then((response) => {
          // console.log(response.data);
          if (response.data.code === 208) {
            this.$store.dispatch("examCodeStatus", true);
            this.fixCodeName = true;
          } else if (response.data.code === 200) {
            this.$store.dispatch("examCodeStatus", false);
            this.fixCodeName = false;
          } else {
            this.globalSystemTool.removeLocalStorage();
          }
        })
        .catch(function (error) {
          // console.log(error);
        });
    },

    updateDesserts(value) {
      this.desserts = value;
      this.dessertsTemp = value;
    },

    updateFilter(value) {
      this.desserts = value;
    },

    async countSignupStatus(value) {
      this.passCount = 0;
      this.nopassCount = 0;
      this.failCount = 0;
      this.quitCount = 0;
      const that = this;
      this.desserts.forEach(function (data) {
        if (data.signupStatus === "3") {
          that.passCount++;
        }

        if (data.signupStatus === "1") {
          that.nopassCount++;
        }

        if (data.signupStatus === "2") {
          that.failCount++;
        }

        if (data.signupStatus === "4") {
          that.quitCount++;
        }
      });
    },
  },

  async mounted() {
    await this.tokenService.renewLT();
    if (this.globalSystemValue.level === "1") {
      this.levelStatus = false;
    }

    await this.getPersonnelInfo();

    if (
      this.$store.state.signupStartTime !== "" &&
      this.$store.state.signupEndTime !== ""
    ) {
      if (
        new Date(this.$store.state.signupStartTime) <=
          new Date(this.globalSystemTool.getNowDataTime()) &&
        new Date(this.globalSystemTool.getNowDataTime()) <=
          new Date(this.$store.state.signupEndTime)
      ) {
        this.contestantShow = true;
      } else if (
        new Date(this.$store.state.signupStartTime) >
        new Date(this.globalSystemTool.getNowDataTime())
      ) {
        this.contestantShow = true;
      }
    } else {
      if (
        localStorage.getItem(this.globalSystemValue.olympic + this.id + "T") !=
          null ||
        localStorage.getItem(this.globalSystemValue.olympic + this.id + "E") !=
          null
      ) {
        const signupStartTime = JSON.parse(
          localStorage.getItem(this.globalSystemValue.olympic + this.id + "T"),
        );
        const signupEndTime = JSON.parse(
          localStorage.getItem(this.globalSystemValue.olympic + this.id + "E"),
        );

        if (
          new Date(signupStartTime.value) <=
            new Date(this.globalSystemTool.getNowDataTime()) &&
          new Date(this.globalSystemTool.getNowDataTime()) <=
            new Date(signupEndTime.value)
        ) {
          this.contestantShow = true;
        } else if (
          new Date(signupStartTime.value) >
          new Date(this.globalSystemTool.getNowDataTime())
        ) {
          this.contestantShow = true;
        }
      } else {
        location.href = "/manage/optionMenu";
      }
    }
  },
};
</script>
