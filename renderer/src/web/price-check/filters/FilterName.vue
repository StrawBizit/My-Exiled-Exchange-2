<template>
  <div class="filter-name poe2-header">
    <button
      class="grow overflow-hidden text-ellipsis border px-5 text-base"
      :class="[
        rarityClass,
        {
          'border-gold-500': showAsActive,
          'border-transparent': !showAsActive,
        },
      ]"
      @click="toggleAccuracy"
    >
      {{ label }}
    </button>
    <button v-if="filters.corrupted" class="px-2" @click="toggleCorrupted">
      <span v-if="!filters.corrupted.value" class="text-gray-600">{{
        t("item.not_corrupted")
      }}</span>
      <span v-else-if="filters.corrupted.twice" class="text-red-500">{{
        t("item.twice_corrupted")
      }}</span>
      <span v-else class="text-red-500">{{ t("item.corrupted") }}</span>
    </button>
  </div>
</template>

<script lang="ts">
import { defineComponent, PropType, computed } from "vue";
import { useI18n } from "vue-i18n";
import { ItemRarity, type ParsedItem } from "@/parser";
import type { ItemFilters } from "./interfaces";
import { CATEGORY_TO_TRADE_ID } from "../trade/pathofexile-trade";

export default defineComponent({
  name: "FilterName",
  props: {
    filters: {
      type: Object as PropType<ItemFilters>,
      required: true,
    },
    item: {
      type: Object as PropType<ParsedItem>,
      required: true,
    },
  },
  setup(props) {
    const { t } = useI18n();

    const label = computed(() => {
      const { filters } = props;
      const activeSearch =
        filters.searchRelaxed && !filters.searchRelaxed.disabled
          ? filters.searchRelaxed
          : filters.searchExact;

      if (activeSearch.name) {
        return activeSearch.name;
      }
      if (activeSearch.baseType) {
        return activeSearch.baseType;
      }
      if (activeSearch.category) {
        const tradeId = CATEGORY_TO_TRADE_ID.get(activeSearch.category)!;
        return t("item_category.prop", [
          t(`item_category.${tradeId.replace(".", "_")}`),
        ]);
      }

      return "??? Report if you see this text";
    });

    // Item name coloured like its in-game tooltip header.
    const rarityClass = computed(() => {
      switch (props.item.rarity) {
        case ItemRarity.Unique:
          return "text-unique";
        case ItemRarity.Rare:
          return "text-rare";
        case ItemRarity.Magic:
          return "text-magic";
        default:
          return "text-normal";
      }
    });

    const showAsActive = computed(() => {
      const { filters } = props;
      return filters.searchRelaxed?.disabled;
    });

    function toggleAccuracy() {
      const { filters } = props;
      if (filters.searchRelaxed) {
        filters.searchRelaxed.disabled = !filters.searchRelaxed.disabled;
      }
    }

    function toggleCorrupted() {
      const { filters } = props;
      if (filters.corrupted) {
        filters.corrupted.value = !filters.corrupted.value;
      }
    }

    return {
      t,
      label,
      rarityClass,
      showAsActive,
      toggleAccuracy,
      toggleCorrupted,
    };
  },
});
</script>

<style lang="postcss">
.filter-name {
  @apply mb-2;
  line-height: 2rem;
  text-shadow: 0 1px 2px #000;
  display: flex;
  justify-content: space-between;
  white-space: nowrap;

  /* Keep the "corrupted" toggle clear of the right-hand diamond. */
  > button + button {
    margin-right: 0.9rem;
  }
}
</style>
