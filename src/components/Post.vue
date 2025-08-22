<template>
    <div class="post">
            <img class="post__img" :src="post.postImg" alt="">
            <h2 @click="console.log(post)" class="post__link">{{ post.category }}</h2>
            <h3 class="post__title">{{ post. desc }}</h3>
            <p class="post__par"> {{ post. info }}</p>
        </div>
</template>

<script>
    export default {
        props: {
            post: {
                type: Object,
                required: true
            }
        }
    }
</script>

<style scoped>
    .post{
        max-width: 370px;
        width: 100%;
        border: 1px solid #e0e0e0;
        margin-top: 30px;
        object-fit: cover;
    }
    .post__img{
        max-width: 370px;
    }

    .post__link{
        margin: 0 auto;
        max-width: 45px;
        font-size: 12px;
        color: #C9A96E;
        text-transform: uppercase;
        font-weight: 400;
        margin-left: 160px;
        margin-top: 20px;
        margin-bottom: 10px;
        text-decoration: none;
    }
    .post__title{
        text-align: center;
        max-width: 285px;
        color: #171717;
        font-size: 20px;
        font-weight: 400;
        margin-left: 43px;
        margin-top: 4px;
    }
    .post__par{
        color: #666666;
        max-width: 175px;
        font-size: 12px;
        font-weight: 400;
        margin-left: 102px;
        margin-bottom: 10px;
    }
    .post__link:hover{
        color: #c18f34;
            cursor: pointer;
    }
</style>