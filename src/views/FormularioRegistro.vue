<template>
  <section class="form-container mx-auto">
    <form @submit.prevent="enviarRegistro" novalidate>
      <div class="mb-3 text-center">
        <label for="nombre" class="form-label">Nombre:</label>
        <input
          type="text"
          id="nombre"
          class="form-control"
          v-model.trim="registro.nombre"
        >
        <small class="text-danger d-block mt-1" v-if="errores.nombre">{{ errores.nombre }}</small>
      </div>

      <div class="mb-3 text-center">
        <label for="correo" class="form-label">Correo:</label>
        <input
          type="email"
          id="correo"
          class="form-control"
          v-model.trim="registro.correo"
        >
        <small class="text-danger d-block mt-1" v-if="errores.correo">{{ errores.correo }}</small>
      </div>

      <div class="mb-3 text-center">
        <label for="password" class="form-label">Contraseña:</label>
        <input
          type="password"
          id="password"
          class="form-control"
          v-model="registro.password"
        >
        <small class="text-danger d-block mt-1" v-if="errores.password">{{ errores.password }}</small>
      </div>

      <div class="mb-3 text-center">
        <label for="repetirPassword" class="form-label">Repetir Contraseña:</label>
        <input
          type="password"
          id="repetirPassword"
          class="form-control"
          v-model="registro.repetirPassword"
        >
        <small class="text-danger d-block mt-1" v-if="errores.repetirPassword">{{ errores.repetirPassword }}</small>
      </div>

      <div class="text-start">
        <button type="submit" class="btn btn-success px-4">Enviar</button>
      </div>
    </form>
  </section>
</template>

<script>
export default {
  name: 'FormularioRegistro',
  data() {
    return {
      registro: {
        nombre: '',
        correo: '',
        password: '',
        repetirPassword: ''
      },
      errores: {
        nombre: '',
        correo: '',
        password: '',
        repetirPassword: ''
      }
    }
  },
  methods: {
    enviarRegistro() {
      this.errores = {
        nombre: '',
        correo: '',
        password: '',
        repetirPassword: ''
      }

      let esValido = true

      if (!this.registro.nombre) {
        this.errores.nombre = 'El campo nombre es requerido'
        esValido = false
      }

      const regexCorreo = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      if (!this.registro.correo) {
        this.errores.correo = 'El campo correo es requerido'
        esValido = false
      } else if (!regexCorreo.test(this.registro.correo)) {
        this.errores.correo = 'Ingrese un formato de correo válido'
        esValido = false
      }

      if (!this.registro.password) {
        this.errores.password = 'El campo contraseña es requerido'
        esValido = false
      }

      if (!this.registro.repetirPassword) {
        this.errores.repetirPassword = 'El campo repetir contraseña es requerido'
        esValido = false
      } else if (this.registro.password !== this.registro.repetirPassword) {
        this.errores.repetirPassword = 'Las contraseñas no coinciden'
        esValido = false
      }

      if (esValido) {
        alert('El registro se ha realizado correctamente')
      }
    }
  }
}
</script>
