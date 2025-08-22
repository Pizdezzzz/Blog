<template>
    <div class="MainPosts">
        <img :src="mainPost.postImg" class="MainPosts__img" alt=""/>
        <h2 @click="console.log(post)" class="MainPosts__link">{{ mainPost.category }}</h2>
        <h3 class="MainPosts__title">{{ mainPost.desc }}</h3>
        <h4 class="MainPosts__text">{{ mainPost.text }}</h4>
        <p class="MainPosts__par"> {{ mainPost.info }}</p>
    </div>
</template>

<script>
    export default {
        name:'mainPost',
        props: {
            mainPost: {
                type: Object,
                required: true
            }
        }
    }
</script>

<style>
    .MainPosts{
        max-width: 770px;
        border: 1px solid #e0e0e0;
        margin-top: 60px;
    }
    .MainPosts__link{
        margin: 0 auto;
        max-width: 47px;
        font-size: 12px;
        color: #C9A96E;
        text-transform: uppercase;
        font-weight: 400;
        margin-left: 30px;
        margin-top: 25px;
        margin-bottom: 10px;
        text-decoration: none;
    }
    .MainPosts__title{
        max-width: 461px;
        color: #171717;
        font-size: 20px;
        font-weight: 400;
        margin-left: 30px;
        margin-top: 6px;
    }
    .MainPosts__text{
        max-width: 248px;
        font-weight: 400;
        font-size: 12px;
        margin-left: 30px;
        margin-top: 11px;

    }
    .MainPosts__par{
        max-width: 614px;
        font-weight: 400;
        font-size: 14px;
        margin-left: 30px;
        margin-top: 14px;
        margin-bottom: 73px;
    }
</style>