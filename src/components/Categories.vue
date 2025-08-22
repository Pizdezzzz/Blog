<template>
    <div class="Categoria">
        <div class="Categoria__head">
            <h1 class="Categoria__head-text">Categories</h1>
        </div>
        <div class="Categoria__subcategory">
            <a class="Categoria__subcategory-title">Fashion</a>
            <div class="Categoria__sub">
                <p class="Categoria__sub-link">(23)</p>
            </div>
            <a class="Categoria__subcategory-title">Style & clothes</a>
            <div class="Categoria__sub">
                <p class="Categoria__sub-link">(7)</p>
            </div>
            <a class="Categoria__subcategory-title">Minimalism</a>
            <div class="Categoria__sub">
                <p class="Categoria__sub-link">(16)</p>
            </div>
            <a class="Categoria__subcategory-title">Black & White</a>
            <div class="Categoria__sub">
                <p class="Categoria__sub-link">(5)</p>
            </div>
            <a class="Categoria__subcategory-title">Modern clothes</a>
            <div class="Categoria__sub">
                <p class="Categoria__sub-link">(12)</p>
            </div>
        </div>
    </div>
</template>

<script>
    export default {
        
    }
</script>

<style lang="scss" scoped>
    .Categoria{
        max-width: 270px;
    }
    .Categoria__head{
        max-width: 270px;
        border: 1px solid #e0e0e0;
    }
    .Categoria__head-text{
        margin: 0 auto;
        font-weight: 400;
        font-size: 16px;
        text-align: center;
    }
    .Categoria__subcategory{
        max-width: 270px;
        border: 1px solid #e0e0e0;
    }
    .Categoria__subcategory-title{
        margin: 0 auto;
        font-weight: 400;
        font-size: 14px;
    }
    .Categoria__sub-link{
        margin: 0 auto;
        font-weight: 400;
        font-size: 14px;
        margin-left: 195px;
    }
</style>