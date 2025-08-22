<template>
        <div class="header">
            <img class="header__title" src="/src/assets/icons/Logotype.svg" alt="Logo">
                <div class="button">
                    <a class="buttton__par">Home</a>
                    <a class="buttton__par">Recipes</a>
                    <a class="buttton__par">Article</a>
                    <a class="buttton__par">Contact</a>
                    <a class="buttton__par">Purchase</a>
                </div>
        </div>
</template>

<script>
    export default {
        
    }
</script>

<style >

.header{
    max-width: 1760px;
    color: black;
    display: flex;
}
.header__title{
    max-width: 128px;
    width: 100%;
    margin-right: 900px;
    margin-left: 80px;
    margin-top: 34px;
    display: block;
    
}

.button{
    display: flex;
}
.buttton__par{
    max-width: 368px;
    width: 100%;
    font-weight: 400;
    font-size: 14px;
    margin-top: 34px;
    padding: 5px;
    margin-right: 30px;
}
.buttton__par:hover{
    color: chocolate;
    cursor: pointer;
}

</style>