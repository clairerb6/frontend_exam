<template>
  <section class="form-container mx-auto">
    <form @submit.prevent="calcularNotas" novalidate>
      <div class="mb-3 text-center">
        <label for="nota1" class="form-label">Nota 1</label>
        <input
          type="number"
          id="nota1"
          class="form-control"
          placeholder="Nota 1"
          v-model.number="notas.nota1"
          min="10"
          max="70"
          required
        >
        <small class="text-danger d-block mt-1" v-if="errores.nota1">{{ errores.nota1 }}</small>
      </div>

      <div class="mb-3 text-center">
        <label for="nota2" class="form-label">Nota 2</label>
        <input
          type="number"
          id="nota2"
          class="form-control"
          placeholder="Nota 2"
          v-model.number="notas.nota2"
          min="10"
          max="70"
          required
        >
        <small class="text-danger d-block mt-1" v-if="errores.nota2">{{ errores.nota2 }}</small>
      </div>

      <div class="mb-3 text-center">
        <label for="nota3" class="form-label">Nota 3</label>
        <input
          type="number"
          id="nota3"
          class="form-control"
          placeholder="Nota 3"
          v-model.number="notas.nota3"
          min="10"
          max="70"
          required
        >
        <small class="text-danger d-block mt-1" v-if="errores.nota3">{{ errores.nota3 }}</small>
      </div>

      <div class="mb-4 text-center">
        <label for="asistencia" class="form-label">Asistencia %</label>
        <input
          type="number"
          id="asistencia"
          class="form-control"
          placeholder="Asistencia"
          v-model.number="notas.asistencia"
          min="0"
          max="100"
          required
        >
        <small class="text-danger d-block mt-1" v-if="errores.asistencia">{{ errores.asistencia }}</small>
      </div>

      <div class="text-center">
        <button type="submit" class="btn btn-primary px-4">Calcular</button>
      </div>
    </form>

    <p v-if="mensajeErrorGeneral" class="text-danger text-center mt-3">
      Por favor, ingrese valores válidos para las notas y la asistencia
    </p>

    <div v-if="resultado !== null" class="text-center mt-4">
      <p class="mb-2">El promedio es: {{ resultado.promedio }}</p>
      <p>Tu estado es: {{ resultado.estado }}</p>
    </div>
  </section>
</template>

<script>
export default {
  name: 'CalculoCalificaciones',
  data() {
    return {
      notas: {
        nota1: '',
        nota2: '',
        nota3: '',
        asistencia: ''
      },
      errores: {
        nota1: '',
        nota2: '',
        nota3: '',
        asistencia: ''
      },
      mensajeErrorGeneral: false,
      resultado: null
    }
  },
  methods: {
    validarNota(valor) {
      if (valor === '' || valor === null || isNaN(valor)) {
        return 'El campo nota es requerido'
      }
      if (valor < 10) {
        return 'El valor debe ser superior o igual a 10'
      }
      if (valor > 70) {
        return 'El valor debe ser inferior o igual a 70'
      }
      return ''
    },
    validarAsistencia(valor) {
      if (valor === '' || valor === null || isNaN(valor)) {
        return 'El campo asistencia es requerido'
      }
      if (valor < 0) {
        return 'El valor debe ser superior o igual a 0'
      }
      if (valor > 100) {
        return 'El valor debe ser inferior o igual a 100'
      }
      return ''
    },
    calcularNotas() {
      this.resultado = null
      this.errores.nota1 = this.validarNota(this.notas.nota1)
      this.errores.nota2 = this.validarNota(this.notas.nota2)
      this.errores.nota3 = this.validarNota(this.notas.nota3)
      this.errores.asistencia = this.validarAsistencia(this.notas.asistencia)

      const hayErrores = Object.values(this.errores).some(err => err !== '')

      if (hayErrores) {
        this.mensajeErrorGeneral = true
        return
      }

      this.mensajeErrorGeneral = false

      // Ponderaciones: Nota 1: 35%, Nota 2: 35%, Nota 3: 30%
      const promedioPonderado =
        (this.notas.nota1 * 0.35) +
        (this.notas.nota2 * 0.35) +
        (this.notas.nota3 * 0.30)

      const promedioFormateado = Number(promedioPonderado.toFixed(2))
      const aprobado = promedioFormateado >= 40 && this.notas.asistencia >= 80

      this.resultado = {
        promedio: promedioFormateado,
        estado: aprobado ? 'Aprobado' : 'Reprobado'
      }
    }
  }
}
</script>
