<template>
  <FormularioVue @aoSalvarTarefa="salvarTarefa"></FormularioVue>
  <div class="lista">
    <BoxVue v-if="listaEstaVazia"> Você não está muito produtivo hoje </BoxVue>
    <TarefaVue
      v-for="tarefa in tarefas"
      :key="tarefa.descricao"
      :tarefa="tarefa"
    />
  </div>
</template>
  
  <script lang="ts">
import { defineComponent } from "vue";
import FormularioVue from "../components/FormularioVue.vue";
import TarefaVue from "../components/TarefaVue.vue";
import ITarefa from "../interfaces/ITarefa";
import BoxVue from "../components/BoxVue.vue";

export default defineComponent({
  name: "App",
  components: { FormularioVue, TarefaVue, BoxVue },
  data() {
    return {
      tarefas: [] as ITarefa[],
    };
  },
  computed: {
    listaEstaVazia(): boolean {
      return this.tarefas.length === 0;
    },
  },
  methods: {
    salvarTarefa(tarefa: ITarefa) {
      this.tarefas.push(tarefa);
    },
  },
});
</script>
  
  <style>
</style>
  