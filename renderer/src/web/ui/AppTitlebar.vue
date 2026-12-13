<template>
  <div :class="$style.titlebar">
    <slot />
    <button @click="emit('click')" class="truncate">{{ title }}</button>
    <button
      @click.stop="emit('close')"
      tabindex="-1"
      :class="[$style.button, $style.close]"
      title="Close"
    >
      <i class="fas fa-window-close"></i>
    </button>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  title?: string;
}>();

const emit = defineEmits<{
  (e: "click" | "close"): void;
}>();
</script>

<style lang="postcss" module>
.titlebar {
  @apply text-gold-300;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 1.75rem;
  line-height: 1.75rem;
  letter-spacing: 0.05em;
  text-shadow: 0 1px 2px #000;
  background:
    linear-gradient(to bottom, rgba(214, 181, 111, 0.12), transparent 70%),
    linear-gradient(to bottom, #2b2219, #100c09);
  border-bottom: 1px solid theme("colors.gold.600");
  box-shadow:
    inset 0 1px 0 rgba(240, 216, 154, 0.2),
    0 1px 0 #000;

  button {
    @apply px-2 pt-px;

    &:hover {
      @apply text-gold-100;
      background: linear-gradient(
        to top,
        rgba(214, 181, 111, 0.05),
        rgba(214, 181, 111, 0.2)
      );
    }

    &.close:hover {
      @apply text-red-200;
      background: theme("colors.red.500");
    }
  }
}
</style>
