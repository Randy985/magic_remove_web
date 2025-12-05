<template>
  <DefaultLayout>
    <v-container class="py-2" style="max-width: 800px;">
      
      <v-card elevation="2" class="pa-8">

        <h1 class="text-h4 font-weight-bold mb-6 text-primary">
          Eliminación de Datos
        </h1>

        <p class="mb-6">
          Magic Remove no requiere registro y no almacena información personal de los usuarios.  
          Las imágenes procesadas no se guardan en servidores propios.
        </p>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">1. Datos que pueden eliminarse</h2>
        <p class="mb-3">
          Dado que la aplicación no crea cuentas ni guarda información del usuario, no existe ningún dato personal almacenado por Neosite Tech.
        </p>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">2. Solicitud de eliminación</h2>
        <p class="mb-4">
          Si deseas solicitar la eliminación de información asociada a servicios de terceros (como anuncios de Google), puedes escribirnos a:
        </p>
        <p class="text-primary font-weight-bold mb-4">neositetech@gmail.com</p>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">3. Tiempo de respuesta</h2>
        <p class="mb-4">
          Las solicitudes se procesan en un plazo máximo de 48 a 72 horas.
        </p>

        <p class="mt-8 text-medium-emphasis">
          Última actualización: 2025
        </p>

      </v-card>

    </v-container>
  </DefaultLayout>
</template>

<script setup>
import DefaultLayout from '@/layouts/DefaultLayout.vue'
</script>
