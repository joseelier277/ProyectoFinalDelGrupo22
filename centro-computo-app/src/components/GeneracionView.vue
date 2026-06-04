<template>
    <div class="container-md mt-5">
        <div class="card">
           <div class="card-header">
            <h2>Lista de Generaciones</h2>
            </div>
            <div class="card-body">
            <table class="table">
                <thead>
                    <tr>
                        <th>Código</th>
                        <th>Nombre</th>
                        <th class="text-end">Acciones</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="gen in generaciones" :key="gen.id">
                        <td>{{gen.id}}</td>
                        <td>{{gen.nombre}}</td>
                        <td class="text-end">
                            <button class="btn btn-warning m-2">Editar</button>
                            <button class="btn btn-danger m-2">Eliminar</button>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div> 
        </div>
    </div>
</template>

<script setup>
import {ref,onMounted} from 'vue'

import {listar} from '../services/generacionservices.js'

const generaciones=ref([]);

onMounted (async()=>
{
    const response= await listar();
    generaciones.value=response;
});
</script>

<style scoped>

</style>
