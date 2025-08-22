<template>
    <div class="Hero">
        <div class="Hero__text">
            <h4 class="Hero__text-title">Travel</h4>
            <h2 class="Hero__text-title-two">A Dress in the Wind: A Quiet Escape Into the Fields</h2>
            <p class="Hero__text-par">June 6, 2019    By Elodie Marchal    4 comments</p>
        </div>
    </div>
    
</template>

<script>
    export default {
        
    }
</script>


<style>
    .Hero{
        margin-top: 34px;
        max-width: 1920px;
        background-image: url('/src/assets/images/Hero.png');
        background-size: cover;
        padding-top: 460px;
        padding-left: 375px;
        padding-bottom: 59px;
    }
    .Hero__text{

        max-width: 560px;
    }
    .Hero__text-title{
        margin: 0;
        max-width: 46px;
        font-weight: 400;
        font-size: 14px;
        color: #FFFFFF;
    }
    .Hero__text-title-two{
        margin: 0;
        max-width: 560px;
        font-weight: 700;
        font-size: 40px;
        color: #FFFFFF;
        padding-top: 4px;
    }
    .Hero__text-par{
        margin: 0;
        max-width: 291px;
        font-weight: 400;
        font-size: 14px;
        color: #FFFFFF;
        padding-top: 10px;
    }

</style>