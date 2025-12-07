<template>
  <button @click="toggle()" class="btn btn-neutral">
    <font-awesome-icon :icon="['fas','globe']"></font-awesome-icon>
  </button>

  <!-- Put this part before </body> tag -->
  <input type="checkbox" v-model="open" class="modal-toggle" />
  <div class="modal" role="dialog">
    <div class="modal-box">
      <h3 class="text-lg font-bold text-black">Sprach auswahl</h3>
      <div class="py-4 text-black">
        <label for="">Wähle deine Sprache</label>
        <select v-model="lang" class="select">
          <option v-for="item in config.language.languages" :value="item">{{$t('lang.'+item)}}</option>
        </select>
      </div>
      <section class="modal-action">
        <button @click="open = false" class="btn btn-error text-white">schließen</button>
      </section>
    </div>
    <label class="modal-backdrop" @click="open = false" >Close</label>
  </div>
</template>

<script setup lang="ts">
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";
import config from '~/pocketstore.json'

const open = ref(false);
const lang = ref('de');
const {setLocale} = useI18n();

const toggle = () => {
  open.value = !open.value;
}

watch(lang, (value) => {
  setLocale(value);
});
</script>