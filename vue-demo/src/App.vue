<template>
  <div>
    <h1>用户信息</h1>
    <div v-if="user">
      <p>姓名: {{ user.name }}</p>
      <p>年龄: {{ user.age }}</p>
      <p>邮箱: {{ user.email }}</p>
    </div>
    <div v-else>加载中...</div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "App",
  data() {
    return {
      user: null,
    };
  },
  mounted() {
    axios
      .get("http://localhost:8080/api/user")
      .then((res) => {
        this.user = res.data;
      })
      .catch((err) => {
        console.error(err);
      });
  },
};
</script>
