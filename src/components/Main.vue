<template>
    <div>
        <div class="Main">
            <div class="tesyGried">
                <Post v-for="post in (posts || []).slice(0, 6)" :key="post.id" :post="post"/>
            </div>

            <MainPosts  v-for="mainPost in mainPosts.slice(0, 1)" :key="mainPost.id" :mainPost="mainPost"/>

            <div class="tesyGried">
                <Post v-for="post in posts.slice(6, 11)" :key="post.id" :post="post"/>
            </div>
        </div>
        <SideBar :SideBar="SideBar"/>
    </div>
</template>

<script>
import Post from "./Post.vue";
import SideBar from "./SideBar.vue";
import MainPosts from "./MainPosts.vue";
    export default {
        components: {
            SideBar,
            Post,
            MainPosts,

        },
        props: {
            posts: {
                type: Array,
                required:true
            },
            mainPosts: {
                type: Array,
                required:true
            },

        },
        name: "Main"
    }
</script>

<style>
    .Main{
        margin-left: 375px;
        margin-top: 60px;
    }
    .tesyGried{
        display: grid;
        grid-template-columns: repeat(2, 370px);
        gap: 30px;
    }
</style>