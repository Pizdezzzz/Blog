<template>
  <div>
    <Header/>
    <Hero/>
    <Main :posts="posts" :mainPosts="mainPosts"/>
    <SideBar :SideBar="SideBar"/>
  </div>
</template>

<script>
import {posts} from "./data/Data.js";
import {mainPosts} from  "./data/Data.js";
import {Card} from './data/Data.js'
import Header from './components/Header.vue';
import Hero from './components/Hero.vue';
import Main from './components/Main.vue';
import SideBar from "./components/SideBar.vue";
import {Cards} from "./data/Data.js";
import {Categories} from './components/Categories.vue'
import {Social} from './data/Data.js'
    export default {
      components: {
          Header,
          Hero,
          Main,
          SideBar,

        },
    data() {
      return {
        posts: posts,
        mainPosts: mainPosts,
        SideBar: [],
      }
    }
  }
</script>

<style>

</style>
