<template>
    <div class="mx-auto" style="max-width: 700px">
    <div class="card">
        <img :src="burguer ? burguer.foto : '/img/banner.jpeg'" class="card-img-top" 
        style="height: 200px; object-fit: cover""
        />

    </div>
    </div>
</template>

<script>
    export default {
        name: 'PedidoComponent',
        props: {
            burguer: {type: Object, default: true},
        },
        data() {
            return {
                listaPontosCarne: [],
                listaComplementos: [],
                listaBebidas: [],
                pontoCarneSelecionado: "",
                nomeClite: "",
                listaComplementosSelecionados: [],
                listaBebidasSelecionadas: [],
            };
        },
        methods: {
            async getTipospontos() {
                const response = await fetch('http://localhost:3000/opcionais');
                this.listaPontosCarne = await response.json();
            },
            async getOpicinais() {
                const response = await fetch('');
                this.listaComplementos = await response.json();
                this.listaBebidas = opcionais.bebidas;
                this.listaBebidas = opcionais.complementos;
            }
        },
        mounted() {
            this.getTipospontos();
            this.getOpicinais();
        },
    };
</script>

