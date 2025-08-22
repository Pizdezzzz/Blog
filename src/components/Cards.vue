<template>
    <div class="Cards">
        <div class="Cards__but">
            <button>About the author</button>
        </div>
        <div  class="Cards__column">
            <img class="Cards__column-img" :src="SideBar.postImg" alt="">
            <h2 @click="console.log(post)" class="Cards__column-name">{{ SideBar.category }}</h2>
            <h3 class="Cards__column-title">{{ SideBar.desc }}</h3>
            <p class="Cards__column-par"> {{ SideBar.info }}</p>
            <button class="Cards__column-button"> {{ SideBar.button }}</button>
        </div>
    </div>
</template>

<script>
import SideBar from './SideBar.vue';

    export default {
        props:{
            SideBar:{
                type: Array,
                required:true
            }
        }
    }
</script>

<style scoped>
    .Cards{
        max-width: 560px;
        width: 100%;
    }
    
    .Cards__but{
        max-width: 270px;
        font-weight: 400;
        border: 1px solid #e0e0e0;
        font-size: 16px;
        background: transparent;
        padding: 15px 74px;
        text-align: center;
        color: black;
    }
    .Cards__column{
        max-width: 270px;
    }
    .Cards__column-img{
        max-width: 270px;
        width: 100%;
    }
    .Cards__column-name{
        margin: 0 auto;
        align-items: center;
        max-width: 103px;
        color: black;
        font-weight: 700;
        font-size: 16px;
    }
    .Cards__column-title{
        max-width: 135px;
        align-items: center;
        color: #B1B1B1;
        font-weight: 400;
        font-size: 14px;
        margin-top: 4px;
    }
    .Cards__column-par{
        max-width: 230px;
        align-items: center;
        color: #666666;
        font-weight: 400;
        font-size: 14px;
    }
    .Cards__column-button{
        max-width: 40px;
        font-weight: 400;
        border: 1px solid #e0e0e0;
        font-size: 12px;
        background: transparent;
        padding: 12px 75px;
        text-align: center;
        color: #C9A96E;
    }
</style>