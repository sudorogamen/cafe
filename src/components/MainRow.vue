<template>
  <div class="mainRow_cotainer">
    <div class="category" v-for="(category, index) in rowList" :key="index">
      <p class="category_name">{{ category.name }}</p>
      <div class="category_list">
        <div
          class="category_item"
          v-for="(item, index) in category.dishes"
          :key="index"
        >
          <img class="category_img" :src="item.img" alt="" />
          <p class="name">{{ item.name }}</p>
          <p class="desc">{{ item.desc }}</p>
          <p class="price">{{ item.price }} <span>р</span></p>
          <div class="count_group">
            <button>-</button>
            <p>1</p>
            <button>+</button>
          </div>
          <button class="buyBtn">Заказать</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import list from "@/list";
export default {
  name: "MainRow",
  components: {},
  props: {},
  data() {
    return {
      rowList: list,
    };
  },
  computed: {},
  methods: {},
  mounted() {},
};
</script>

<style scoped>
.mainRow_cotainer {
  max-width: 1200px;
  padding: 0 10px;
  margin: 10px auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.category {
   gap: 5px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.category_name{
  box-shadow: inset 0 0 10px 1px ;
  height: 60px;
  width: 100%;
  font-size: 24px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 5px;
}
.category_list {
  justify-content: center;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: auto;
  gap: 10px;
}

.category_item {
  border-radius: 5px;
  padding: 5px;
   border: 1px rgb(22, 22, 22) solid;

  gap: 10px;
  display: flex;
  flex-direction: column;
  align-items: self-start;
}
.category_img {
  width: 100%;
  height: 40%;
  overflow: hidden;
}

.name {
  font-size: 20px;
  font-weight: 450;
}
.desc {
  font-size: 16px;
  color: rgb(61, 61, 61);
}
.price {
  font-size: 20px;
}
.count_group {
  width: 100%;
  font-size: 20px;
  
  margin-top: auto;
  display: flex;
  align-items: center;
  justify-content: space-around;
  gap: 10px;
  height: 40px;
  width: 100%;
  border-radius: 5px;
  border: 1px rgb(22, 22, 22) solid;
}
.buyBtn {
  font-size: 18px;
  padding: 5px;
  height: 40px;
  width: 100%;
  border-radius: 5px;
  border: 1px rgb(22, 22, 22) solid;
  margin-bottom: 10px;
}

@media (max-width: 450px) {
  .category_img {
    height: 100px;
  }
}
@media (min-width: 768px) {
}

@media (min-width: 1024px) {
  .category_list {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
