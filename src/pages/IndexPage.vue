<template>
  <q-page class="flex flex-center q-pa-md page-background">
    
    <q-card class="presentation-card shadow-10">
      
      <q-card-section class="bg-primary text-white text-center q-py-lg header-section">
        <q-avatar size="100px" class="q-mb-md avatar-shadow">
          <img src="https://cdn.quasar.dev/logo-v2/svg/logo.svg" alt="Avatar"> 
        </q-avatar>
        <div class="text-h4 text-weight-bold">Fátima del Rosario Rivasplata Nuñez</div>
        <div class="text-subtitle1">Ingeniera de Tecnologías de la Información y Sistemas</div>
      </q-card-section>

      
      <q-card-section class="q-pt-lg">
        <p class="text-body1 text-grey-8">
          Me dirijo con gran entusiasmo como estudiante de la Universidad ESAN, cursando la apasionante carrera de Ingeniería de Tecnologías de la Información y Sistemas. Mi formación me ha proporcionado una sólida base en los fundamentos tecnológicos y una visión clara de cómo la innovación puede transformar organizaciones.
        </p>
      </q-card-section>

      
      <q-card-section>
        <div class="text-h6 text-primary q-mb-sm">Mis Aspiraciones y Compromiso</div>
        <p class="text-body1 text-grey-8">
          Mi principal objetivo es expandirme y desarrollarme en el campo del diseño y desarrollo de aplicaciones móviles. Estoy convencida de que la creación de soluciones intuitivas y eficientes para dispositivos móviles es clave en el panorama digital actual. Busco una oportunidad donde pueda aplicar mis conocimientos, aprender de profesionales experimentados y contribuir activamente al desarrollo de proyectos innovadores.
        </p>
        <q-list dense>
          <q-item>
            <q-item-section avatar>
              <q-icon name="phone_android" color="primary" />
            </q-item-section>
            <q-item-section>Diseño de UI/UX para apps móviles</q-item-section>
          </q-item>
          <q-item>
            <q-item-section avatar>
              <q-icon name="developer_mode" color="primary" />
            </q-item-section>
            <q-item-section>Desarrollo front-end con Vue.js y Quasar</q-item-section>
          </q-item>
          <q-item>
            <q-item-section avatar>
              <q-icon name="lightbulb_outline" color="primary" />
            </q-item-section>
            <q-item-section>Explorar nuevas tecnologías y frameworks</q-item-section>
          </q-item>
        </q-list>
      </q-card-section>

      
      <q-card-section class="bg-grey-2 text-center q-pa-lg footer-section">
        <p class="text-body1 q-mb-sm">
          Agradezco sinceramente su tiempo y consideración. Estoy a su disposición para discutir cómo mis habilidades y mi pasión por el desarrollo móvil pueden beneficiar a su equipo.
        </p>
        <div class="text-body2 text-grey-7">
          <q-icon name="email" class="q-mr-xs" /> Email: 22200268@ue.edu.pe <br>
          <q-icon name="link" class="q-mr-xs" /> Ig: Faty Rivasplata <br>
          <q-icon name="phone" class="q-mr-xs" /> Teléfono: 931041565
        </div>
      </q-card-section>

    </q-card>
  </q-page>
</template>

<script setup>
// Usando Composition API. No se necesita lógica aquí para una carta estática.
</script>

<style lang="scss" scoped>
// IMPORTANTE: Aquí NO re-definimos $primary, usamos el del archivo de variables globales.

.page-background {
  // Degradado de rosa claro para el fondo de la página
  background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 100%); 
  min-height: 100vh; 
  align-items: center;
  justify-content: center;
}

.presentation-card {
  width: 850px; 
  max-width: 95vw; 
  border-radius: 15px; 
  overflow: hidden; 
  margin-top: 40px; 
  margin-bottom: 40px; 
}

.header-section {
  border-bottom: 5px solid rgba(255, 255, 255, 0.3);
  position: relative;
  &::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    height: 5px;
    // Utilizamos $primary, que ahora está definido globalmente en el archivo SCSS de Quasar.
    background: linear-gradient(90deg, #ff80ab, $primary, #ea80fc); 
  }
}

.footer-section {
  border-top: 1px solid #ddd;
}

.avatar-shadow {
  box-shadow: 0 0 0 5px rgba(255, 255, 255, 0.3);
}

.text-body1 {
  line-height: 1.7;
}
.q-list {
  background-color: #fff; 
  border-radius: 8px;
  padding: 8px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}
</style>