<template>
    <div class="Card">
        <div class="Card__buton">
            <button class="Card__buton-button"></button>
        </div>
        <div class="Card__column">
            <<img class="Card__column-img" :src="Card.postImg" alt="">
            <h2 class="Card__column-title">{{ post.desc }}</h2>
            <p class="Card__column-par"> {{ post. info }}</p>
        </div>
    </div>
</template>

<script>
    export default {
        props:{
            Card:{
                type: Object,
                required: true
            }
        }
    }
</script>

<style scoped>
    .Card{
        max-width: 397px;
        border: 1px solid #e0e0e0;
    }
    .Card__buton{
        max-width: 270px;
        border: 1px solid #e0e0e0;
    }
    .Card__buton-button{
        max-width: 270px;
        font-weight: 400;
        font-size: 16px;
        background: transparent;
        padding: 15px 83px;
        text-align: center;
        color: black;
    }
    .Card__column{
        max-width: 331px;
    }
</style>