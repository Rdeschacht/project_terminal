<script setup>
import theader from './components/terminalHeader.vue';
import thistory from './components/terminalHistory.vue';
import tinput from './components/terminalInput.vue';

import algemeneHeader from './components/header.vue';
import algemeneFooter from './components/algemeneFooter.vue';
</script>

<template>
  <algemeneHeader />

  <div class="c-terminal__wrapper">
    <div class="c-terminal c-terminal--dark js-terminal">
      <div class="c-terminal__header">
        <div class="c-terminal__buttons">
          <span class="c-terminal__button c-terminal__button--red"></span>
          <span class="c-terminal__button c-terminal__button--yellow"></span>
          <span class="c-terminal__button c-terminal__button--green"></span>
        </div>
        <div class="c-terminal__title">&lt; CodeShell &gt;</div>
      </div>

      <div class="c-terminal__body">
        <div class="c-terminal__history js-terminal-history">
          <pre class="c-terminal__line">minime % git status</pre>
          <pre class="c-terminal__line">On branch main</pre>
          <pre class="c-terminal__line">nothing to commit, working tree clean</pre>
        </div>

        <div class="c-terminal__input-wrapper">
          <span class="c-terminal__prompt">minime %</span>
          <input type="text" class="c-terminal__input js-terminal-input" placeholder="type a command..." autocomplete="off" />
        </div>
      </div>
    </div>
  </div>

  <div class="c-terminal__chevron js-terminal-chevron fixed-bottom mb-4 ms-4">
    <i class="bi bi-gear-fill"></i>
  </div>

  <theader />
  <thistory />
  <tinput />

  <algemeneFooter />
</template>

<style lang="scss">
@use './styles/variable.scss' as *;

.c-terminal__wrapper {
  display: flex;
  justify-content: center;
  padding-top: 2rem;
  width: 100%;
  height: 100vh;
}

.c-terminal {
  width: 40rem;
  height: 25rem;
  border-radius: $radius;
  box-shadow: 0 0.125rem 0.625rem rgba(0, 0, 0, 0.25);
  display: flex;
  flex-direction: column;
  font-family: $font;
  overflow: hidden;
  position: relative;

  &__header {
    background: $header-bg;
    box-shadow: 0 0.0625rem 0 #d2d2d2;
    height: 2.5rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 0.75rem;
  }

  &__buttons {
    display: flex;
  }

  &__button {
    width: 0.875rem;
    height: 0.875rem;
    border-radius: 50%;

    &--red {
      background: $btn-red;
    }
    &--yellow {
      background: $btn-yellow;
    }
    &--green {
      background: $btn-green;
    }
  }

  &__title {
    font-size: 0.7rem;
    font-weight: 700;
    color: $bg;
    text-align: center;
    flex: 1;
  }

  &__body {
    flex: 1;
    padding: 0.75rem;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    overflow-y: auto;
    background: $bg;
  }

  &__history {
    flex: 1;
    overflow-y: auto;
    margin-bottom: 0.5rem;
  }

  &__line {
    margin: 0;
    font-size: 0.7rem;
    line-height: 1rem;
    white-space: pre-wrap;
    color: $text;
  }

  &__input-wrapper {
    display: flex;
    align-items: center;
  }

  &__prompt {
    font-weight: 700;
    font-size: 0.7rem;
    color: $text;
  }

  &__input {
    background: transparent;
    border: none;
    outline: none;
    color: $text;
    font-family: inherit;
    font-size: 0.7rem;
    flex: 1;
  }

  &__chevron {
    position: absolute;
    bottom: 0.75rem;
    left: 0.75rem;
    width: 3.5rem;
    height: 3.5rem;
    background: $chevron-bg;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    transition:
      background 0.3s ease,
      transform 0.2s ease;
    cursor: pointer;
    box-shadow: 0 0.25rem 0.75rem rgba(0, 0, 0, 0.3);

    i {
      font-size: 1.5rem;
      color: $text;
      pointer-events: none;
    }

    &:hover {
      background: $chevron-hover;
      transform: translateY(0.125rem);
    }
    &:active {
      transform: translateY(0.25rem);
    }

    &--dark {
      background: $bg;
      color: $text;
    }
  }
}
</style>
