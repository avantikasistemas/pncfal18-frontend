<template>
  <div class="page">
    <header class="titlebar">
      <h1>FAL-18 "REGISTRO DE PRODUCTO Y/O EQUIPO NO CONFORME</h1>
      <label class="num">
        <span>No.</span>
        <input class="input readonly" :value="f.num_revision" readonly />
      </label>
    </header>

    <div class="layout">
      <!-- ===================== COLUMNA PRINCIPAL ===================== -->
      <div class="main">
        <fieldset class="group">
          <legend>DATOS DEL EQUIPO Y/O PRODUCTO</legend>
          <div class="grid grid-3">
            <label class="field">
              <span>Fecha de Revisión:</span>
              <input type="date" class="input" v-model="f.fecha_revision" />
            </label>
            <label class="field">
              <span>Referencia:</span>
              <input class="input readonly" v-model="f.referencia" readonly />
            </label>
            <div></div>

            <label class="field">
              <span>Producto:</span>
              <input class="input" v-model="f.producto" />
            </label>
            <label class="field">
              <span>Modelo:</span>
              <input class="input" v-model="f.modelo" />
            </label>
            <label class="field">
              <span>Marca:</span>
              <input class="input" v-model="f.marca" />
            </label>

            <label class="field">
              <span>Serie:</span>
              <input class="input" v-model="f.serie" />
            </label>
            <label class="field col-2">
              <span>Causal Producto No Conforme:</span>
              <select class="input" v-model="f.causal_pnc">
                <option value="" disabled>Seleccione</option>
                <option v-for="c in causales" :key="c" :value="c">{{ c }}</option>
              </select>
            </label>

            <label class="field col-3 lookup">
              <span>Proveedor:</span>
              <input
                type="text"
                class="input"
                v-model="proveedorInput"
                placeholder="Escriba para buscar..."
                autocomplete="off"
                @input="filtrarProveedores"
                @focus="filtrarProveedores(); showProveedorList = true"
                @blur="ocultarProveedorList"
              />
              <ul v-if="showProveedorList && proveedoresFiltrados.length" class="lookup-list">
                <li
                  v-for="p in proveedoresFiltrados"
                  :key="p.nombre"
                  @mousedown.prevent="seleccionarProveedor(p)"
                >
                  {{ p.nombre }}
                </li>
              </ul>
            </label>
          </div>
        </fieldset>

        <fieldset class="group">
          <legend>DATOS TECNICOS</legend>
          <div class="grid grid-3">
            <label class="field">
              <span>Numero de Remisión/Factura:</span>
              <input type="text" class="input" v-model="f.remision_factura" />
            </label>
            <label class="field">
              <span>Fecha:</span>
              <input type="date" class="input" v-model="f.fecha_remision" />
            </label>
            <div></div>

            <label class="field">
              <span>Cantidad No Conforme:</span>
              <input class="input" v-model="f.cantidad_nc" @keypress="soloNumeros" />
            </label>
            <div class="field">
              <span>Maneja Lote:</span>
              <div class="radio-row">
                <label><input type="radio" value="si" v-model="f.maneja_lote" /> Si</label>
                <label><input type="radio" value="no" v-model="f.maneja_lote" /> No</label>
                <input class="input" v-model="f.lote" :disabled="f.maneja_lote !== 'si'" placeholder="Lote" />
              </div>
            </div>
            <label class="field">
              <span>Fecha de Vencimiento:</span>
              <input type="date" class="input" v-model="f.fecha_vencimiento" :disabled="f.maneja_lote !== 'si'" />
            </label>

            <div class="field">
              <span>Maneja Serial:</span>
              <div class="radio-row">
                <label><input type="radio" value="si" v-model="f.maneja_serial" /> Si</label>
                <label><input type="radio" value="no" v-model="f.maneja_serial" /> No</label>
                <input class="input" v-model="f.serial" :disabled="f.maneja_serial !== 'si'" placeholder="Serial" />
              </div>
            </div>
          </div>
        </fieldset>

        <fieldset class="group">
          <legend>DESCRIPCION DE LA NO CONFORMIDAD(ES) DEL PRODUCTO Y/O EQUIPO:</legend>
          <textarea class="input textarea" rows="4" v-model="f.descripcion_nc"></textarea>
        </fieldset>

        <fieldset class="group">
          <legend>TRATAMIENTO DEL PRODUCTO:</legend>
          <textarea class="input textarea" rows="4" v-model="f.tratamiento_pnc" :disabled="!puedeEditarTratamiento"></textarea>
        </fieldset>

        <fieldset class="group">
          <div class="grid grid-3">
            <label class="field col-2">
              <span>Autorizada Por:</span>
              <select class="input" v-model="f.autoriza" :disabled="!puedeEditarTratamiento">
                <option value="" disabled>Seleccione</option>
                <option v-for="a in listAutorizados" :key="a.id ?? a" :value="a.nombre ?? a">
                  {{ a.nombre ?? a }}
                </option>
              </select>
            </label>
          </div>
        </fieldset>

        <fieldset class="group">
          <legend>VERIFICACION DE QUE EL PRODUCTO CORREGIDO CUMPLE CON LOS REQUISITOS (SI APLICA):</legend>
          <textarea class="input textarea" rows="4" v-model="f.verificacion" :disabled="!puedeEditarTratamiento"></textarea>
        </fieldset>
      </div>

      <!-- ===================== BARRA LATERAL ===================== -->
      <aside class="sidebar">
        <div class="side-row checks">
          <label><input type="checkbox" v-model="esNuevo" @change="onModoChange('nuevo')" /> Nuevo</label>
          <label><input type="checkbox" v-model="esModificar" @change="onModoChange('modificar')" /> Modificar</label>
        </div>

        <button class="btn ghost full" type="button" @click="buscar">Buscar</button>
        <button class="btn primary full" type="button" @click="enviarYGuardar">Enviar y Guardar</button>

        <label class="field">
          <span>Por Referencia:</span>
          <input class="input" v-model="f.txreferenciaprod" :disabled="!esNuevo" @keyup.enter="buscar" />
        </label>

        <label class="field">
          <span>Por Registro:</span>
          <input class="input" v-model="f.txregistropnc" :disabled="esNuevo" @keyup.enter="buscar" />
        </label>

        <div class="evidencia" v-for="(ev, idx) in evidencias" :key="idx">
          <button class="btn ghost full" type="button" @click="ev.input.click()">Cargar</button>
          <input
            type="file"
            accept="image/jpeg"
            class="hidden-file"
            :ref="(el) => (ev.input = el)"
            @change="(e) => cargarImagen(e, idx)"
          />
          <div class="preview" v-if="ev.url">
            <img :src="ev.url" alt="evidencia" />
          </div>
        </div>

        <label class="field">
          <span>Usuario que Reporta:</span>
          <select class="input" v-model="f.usuario_reporta">
            <option value="" disabled>Seleccione</option>
            <option v-for="u in listUsuariosReporta" :key="u.id ?? u" :value="u.nombre ?? u">
              {{ u.nombre ?? u }}
            </option>
          </select>
        </label>

        <label class="field">
          <span>Estado:</span>
          <select class="input" v-model="f.estado">
            <option value="" disabled>Seleccione</option>
            <option v-for="e in estados" :key="e" :value="e">{{ e }}</option>
          </select>
        </label>

        <div class="logo">
          <img src="/avantika-logo.jpg" alt="Avántika" />
        </div>
      </aside>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import axios from 'axios'
import apiUrl from '../../config.js'

const http = (path, body = {}) =>
  axios.post(`${apiUrl}${path}`, body, { headers: { Accept: 'application/json' } })

function mensajeError(error, fallback) {
  return error?.response?.data?.message || fallback
}

const causales = [
  'Producto con FV corta no autorizada',
  'Producto con mala presentación',
  'Producto derramado',
  'Producto faltante',
  'Producto golpeado',
  'Producto incompleto',
  'Producto partido',
  'Producto sin cadena de frio',
  'Producto sobrante',
  'Producto trocado',
]
const estados = ['Abierto', 'Cerrado']

const listProveedores = ref([])
const listAutorizados = ref([])
const listUsuariosReporta = ref([])

const proveedorInput = ref('')
const proveedoresFiltrados = ref([])
const showProveedorList = ref(false)

function filtrarProveedores() {
  const texto = proveedorInput.value.trim().toLowerCase()
  const fuente = listProveedores.value
  proveedoresFiltrados.value = (
    texto ? fuente.filter((p) => p.nombre.toLowerCase().includes(texto)) : fuente
  ).slice(0, 30)
}

function seleccionarProveedor(p) {
  f.proveedor = p.nombre
  proveedorInput.value = p.nombre
  showProveedorList.value = false
}

function ocultarProveedorList() {
  setTimeout(() => {
    showProveedorList.value = false
  }, 150)
}

async function cargarDatosIniciales() {
  try {
    const { data } = await http('/pnc/datos_iniciales')
    listProveedores.value = data.data.proveedores
    listAutorizados.value = data.data.autorizados
    listUsuariosReporta.value = data.data.usuarios_reporta
    f.num_revision = data.data.siguiente_num_revision
  } catch (error) {
    alert(mensajeError(error, 'No fue posible cargar los datos iniciales del formulario'))
  }
}

const base = {
  num_revision: '',
  fecha_revision: new Date().toISOString().slice(0, 10),
  referencia: '',
  producto: '',
  modelo: '',
  marca: '',
  serie: '',
  causal_pnc: '',
  proveedor: '',
  remision_factura: '',
  fecha_remision: new Date().toISOString().slice(0, 10),
  cantidad_nc: '',
  maneja_lote: 'no',
  lote: '',
  fecha_vencimiento: '',
  maneja_serial: 'no',
  serial: '',
  descripcion_nc: '',
  tratamiento_pnc: '',
  autoriza: '',
  verificacion: '',
  usuario_reporta: '',
  estado: '',
  txreferenciaprod: '',
  txregistropnc: '',
}
const f = reactive({ ...base })

const esNuevo = ref(true)
const esModificar = ref(false)
const puedeEditarTratamiento = computed(() => esModificar.value)

function onModoChange(origen) {
  if (origen === 'nuevo' && esNuevo.value) {
    esModificar.value = false
  } else if (origen === 'modificar' && esModificar.value) {
    esNuevo.value = false
  } else if (!esNuevo.value && !esModificar.value) {
    // siempre debe quedar un modo activo
    if (origen === 'nuevo') esModificar.value = true
    else esNuevo.value = true
  }
}

function soloNumeros(e) {
  if (!/[0-9]/.test(e.key)) e.preventDefault()
}

const evidencias = reactive([
  { input: null, file: null, url: '' },
  { input: null, file: null, url: '' },
  { input: null, file: null, url: '' },
])

function fileToBase64(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = () => resolve(reader.result)
    reader.onerror = reject
    reader.readAsDataURL(file)
  })
}

async function cargarImagen(e, idx) {
  const file = e.target.files?.[0]
  if (!file) return
  evidencias[idx].file = file
  evidencias[idx].url = URL.createObjectURL(file)
  evidencias[idx].base64 = await fileToBase64(file)
}

function evidenciasParaEnviar() {
  return evidencias
    .filter((ev) => ev.file && ev.base64)
    .map((ev) => ({
      nombre: ev.file.name,
      contenido_base64: ev.base64,
      content_type: ev.file.type || 'image/jpeg',
    }))
}

function limpiarFormulario() {
  Object.assign(f, base)
  proveedorInput.value = ''
  proveedoresFiltrados.value = []
  evidencias.forEach((ev) => {
    ev.file = null
    ev.url = ''
    ev.base64 = ''
    if (ev.input) ev.input.value = ''
  })
}

async function buscar() {
  if (esNuevo.value) {
    if (!f.txreferenciaprod) {
      alert('Favor Digite la referencia a Buscar')
      return
    }
    try {
      const { data } = await http('/pnc/consultar_referencia', { codigo: f.txreferenciaprod })
      const r = data.data
      f.producto = r.descripcion
      f.marca = r.generico
      f.referencia = f.txreferenciaprod
    } catch (error) {
      alert(mensajeError(error, `Código ${f.txreferenciaprod} No Existe`))
      f.txreferenciaprod = ''
    }
    return
  }

  if (!f.txregistropnc) {
    alert('Favor Digite el registro a Modificar')
    return
  }
  try {
    const { data } = await http('/pnc/consultar_revision', { num_revision: f.txregistropnc })
    const r = data.data
    f.num_revision = r.num_revision
    f.fecha_revision = r.fecha_revision
    f.producto = r.equipo
    f.modelo = r.modelo
    f.marca = r.marca
    f.referencia = r.referencia
    f.serie = r.serie
    f.causal_pnc = r.causal_pnc
    f.proveedor = (r.proveedor || '').trim()
    proveedorInput.value = f.proveedor
    f.remision_factura = r.remision_factura
    f.fecha_remision = r.fecha_remision
    f.cantidad_nc = r.cantidad_nc
    f.lote = r.lote
    f.maneja_lote = r.lote ? 'si' : 'no'
    f.fecha_vencimiento = r.fecha_vencimiento
    f.serial = r.serial
    f.maneja_serial = r.serial ? 'si' : 'no'
    f.descripcion_nc = r.descripcion_nc
    f.tratamiento_pnc = r.tratamiento_pnc
    f.autoriza = (r.autoriza || '').trim()
    f.verificacion = r.verificacion
    f.usuario_reporta = (r.usuario_reporta || '').trim()
    f.estado = (r.estado || '').trim()
  } catch (error) {
    alert(mensajeError(error, `El Registro ${f.txregistropnc} No existe`))
  }
}

async function enviarYGuardar() {
  if (!f.producto || !f.usuario_reporta || !f.proveedor || !f.estado) {
    alert('Faltan campos por digitar')
    return
  }

  try {
    if (esNuevo.value) {
      await http('/pnc/guardar_revision', {
        fecha_revision: f.fecha_revision,
        producto: f.producto,
        modelo: f.modelo,
        marca: f.marca,
        referencia: f.referencia,
        serie: f.serie,
        causal_pnc: f.causal_pnc,
        proveedor: f.proveedor,
        remision_factura: f.remision_factura,
        fecha_remision: f.fecha_remision,
        cantidad_nc: f.cantidad_nc,
        lote: f.maneja_lote === 'si' ? f.lote : '',
        serial: f.maneja_serial === 'si' ? f.serial : '',
        fecha_vencimiento: f.maneja_lote === 'si' ? f.fecha_vencimiento : '',
        descripcion_nc: f.descripcion_nc,
        tratamiento_pnc: f.tratamiento_pnc,
        autoriza: f.autoriza,
        verificacion: f.verificacion,
        usuario_reporta: f.usuario_reporta,
        estado: f.estado,
        evidencias: evidenciasParaEnviar(),
      })
      alert('Producto Insertado Correctamente')
    } else {
      await http('/pnc/actualizar_revision', {
        num_revision: f.txregistropnc,
        tratamiento_pnc: f.tratamiento_pnc,
        autoriza: f.autoriza,
        verificacion: f.verificacion,
        estado: f.estado,
        evidencias: evidenciasParaEnviar(),
      })
      alert(`Registro No. ${f.txregistropnc} actualizado`)
    }
    limpiarFormulario()
    await cargarDatosIniciales()
  } catch (error) {
    alert(mensajeError(error, 'No fue posible guardar el registro'))
  }
}

onMounted(cargarDatosIniciales)
</script>

<style scoped>
.page {
  --line: #c7cdd6;
  --card: #ffffff;
  --ink: #1f2937;
  --muted: #6b7280;
  --primary: #1a56c4;
  --primary-dark: #123f92;

  max-width: 1180px;
  margin: 0 auto;
  padding: 20px;
  color: var(--ink);
  font-family: system-ui, Segoe UI, Arial, sans-serif;
  text-align: left;
}

.titlebar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 16px;
}
.titlebar h1 {
  font-size: 15px;
  font-weight: 700;
  margin: 0;
}
.num {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  white-space: nowrap;
}
.num .input {
  width: 90px;
}

.layout {
  display: grid;
  grid-template-columns: 1fr 260px;
  gap: 18px;
  align-items: start;
}
@media (max-width: 900px) {
  .layout {
    grid-template-columns: 1fr;
  }
}

.main {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.group {
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 14px;
  background: var(--card);
}
.group legend {
  padding: 0 6px;
  font-size: 12px;
  font-weight: 700;
  color: var(--ink);
}

.grid {
  display: grid;
  gap: 10px 16px;
}
.grid-3 {
  grid-template-columns: repeat(3, 1fr);
}
@media (max-width: 700px) {
  .grid-3 {
    grid-template-columns: 1fr;
  }
}
.col-2 {
  grid-column: span 2;
}
.col-3 {
  grid-column: span 3;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 13px;
}
.field span {
  color: var(--muted);
  font-weight: 600;
}

.lookup {
  position: relative;
}
.lookup-list {
  position: absolute;
  z-index: 20;
  left: 0;
  right: 0;
  top: 100%;
  margin: 4px 0 0;
  padding: 4px;
  list-style: none;
  max-height: 220px;
  overflow-y: auto;
  background: #fff;
  border: 1px solid var(--line);
  border-radius: 8px;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.12);
}
.lookup-list li {
  padding: 7px 9px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 13px;
}
.lookup-list li:hover {
  background: #eef2fb;
}

.input {
  border: 1px solid var(--line);
  border-radius: 6px;
  padding: 7px 9px;
  font-size: 13px;
  background: #fff;
  color: var(--ink);
  width: 100%;
  box-sizing: border-box;
}
.input:disabled {
  background: #f1f2f4;
  color: var(--muted);
}
.input.readonly {
  background: #f1f2f4;
}
.textarea {
  resize: vertical;
  font-family: inherit;
}

.radio-row {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}
.radio-row label {
  display: flex;
  align-items: center;
  gap: 4px;
  font-weight: 400;
  color: var(--ink);
  white-space: nowrap;
}
.radio-row .input {
  flex: 1;
  min-width: 90px;
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 10px;
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 14px;
  background: var(--card);
}
.side-row.checks {
  display: flex;
  gap: 16px;
  font-size: 13px;
}

.btn {
  border: 1px solid var(--line);
  border-radius: 6px;
  padding: 8px 12px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  background: #f3f4f6;
  color: var(--ink);
}
.btn.full {
  width: 100%;
}
.btn.primary {
  background: var(--primary);
  border-color: var(--primary-dark);
  color: #fff;
}
.btn.primary:hover {
  background: var(--primary-dark);
}
.btn.ghost:hover {
  background: #e5e7eb;
}

.hidden-file {
  display: none;
}
.evidencia {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.preview img {
  width: 100%;
  height: 90px;
  object-fit: cover;
  border-radius: 6px;
  border: 1px solid var(--line);
}

.logo {
  margin-top: auto;
  text-align: center;
  padding-top: 10px;
}
.logo img {
  max-width: 170px;
}
</style>
