<template>
  <DefaultLayout>
    <v-container class="py-2" style="max-width: 800px;">
      
      <v-card elevation="2" class="pa-8">

        <h1 class="text-h4 font-weight-bold mb-6 text-primary">
          Política de Privacidad – Magic Remove
        </h1>

        <p class="mb-6">
          Magic Remove es una aplicación desarrollada por Neosite Tech para editar imágenes mediante herramientas de Inteligencia Artificial, como eliminación de fondo y mejora de calidad. La app no requiere registro ni recopila información personal.
        </p>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">1. Información que recopilamos</h2>
        <p class="mb-3">Magic Remove no solicita correo, nombre ni ningún dato personal.  
        Solo se procesan:</p>

        <v-list density="compact">
          <v-list-item>Imágenes seleccionadas por el usuario para su edición.</v-list-item>
          <v-list-item>Datos técnicos mínimos utilizados por Google AdMob para mostrar anuncios.</v-list-item>
        </v-list>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">2. Uso de la información</h2>
        <v-list density="compact">
          <v-list-item>Procesar las imágenes que el usuario selecciona.</v-list-item>
          <v-list-item>Mejorar la experiencia dentro de la app.</v-list-item>
          <v-list-item>Mostrar anuncios mediante Google Mobile Ads.</v-list-item>
        </v-list>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">3. Servicios de terceros utilizados</h2>

        <h3 class="text-h6 font-weight-medium mt-6 mb-2">Google Mobile Ads (AdMob)</h3>
        <p class="mb-4">Usado para mostrar anuncios dentro de la app. AdMob puede recopilar identificadores del dispositivo con fines publicitarios.</p>

        <h3 class="text-h6 font-weight-medium mt-6 mb-2">Servicios de IA para edición de imágenes</h3>
        <p class="mb-4">Las imágenes enviadas para procesamiento son usadas únicamente para generar resultados y no se almacenan permanentemente.</p>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">4. Eliminación de datos</h2>
        <p class="mb-4">
          La aplicación no almacena datos personales.  
          Si deseas solicitar la eliminación de información relacionada con servicios externos (como anuncios), puedes contactarnos en:
        </p>
        <p class="text-primary font-weight-bold mb-4">neositetech@gmail.com</p>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">5. Seguridad</h2>
        <v-list density="compact">
          <v-list-item>Las imágenes no se guardan en servidores propios.</v-list-item>
          <v-list-item>No compartimos información personal con terceros.</v-list-item>
          <v-list-item>No almacenamos copias de seguridad de los procesos realizados.</v-list-item>
        </v-list>

        <h2 class="text-h5 font-weight-medium mt-8 mb-3">6. Información de contacto</h2>
        <p class="mb-8">
          Para consultas sobre esta política, escríbenos a:<br>
          <strong class="text-primary">neositetech@gmail.com</strong>
        </p>

        <p class="text-medium-emphasis">Última actualización: 2025</p>

      </v-card>

    </v-container>
  </DefaultLayout>
</template>

<script setup>
import DefaultLayout from '@/layouts/DefaultLayout.vue'
</script>
