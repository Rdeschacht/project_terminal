<template>
  <footer class="c-footer">
    <div class="container">
      <div class="row">
        <div class="col-12 col-sm-3">
          <h3 class="c-footer__title">Menu</h3>
          <ul class="c-footer__list">
            <li><a class="c-footer__item" href="#">Home</a></li>
            <li><a class="c-footer__item" href="#">About</a></li>
            <li><a class="c-footer__item" href="#">Docs</a></li>
          </ul>
        </div>
        <div class="col-12 col-sm-3">
          <h3 class="c-footer__title">Juridische Info</h3>
          <ul class="c-footer__list">
            <li><a class="c-footer__item" href="#" target="_blank">Algemene Voorwaarden</a></li>
          </ul>
        </div>
        <div class="col-3 offset-3">
          <h1>< CodeShell ></h1>
        </div>
      </div>
      <div class="row my-4 align-items-center">
        <div class="col-5 c-footer__line"></div>
        <div class="col-2 c-footer__social-container">
          <div class="c-footer__social">
            <a href="#" target="_blank" class="c-footer__social-link" aria-label="Facebook">
              <i class="bi bi-facebook"></i>
            </a>
            <a href="#" target="_blank" class="c-footer__social-link" aria-label="Instagram">
              <i class="bi bi-instagram"></i>
            </a>
          </div>
        </div>
        <div class="col-5 c-footer__line"></div>
      </div>
    </div>
  </footer>
</template>

<style lang="scss">
@use '../styles/variable.scss' as *;

.c-footer {
  width: 100%;
  padding: 3.75rem 0 1.875rem 0;
  border-top: 2px solid $chevron-bg;
  position: relative;

  &__title {
    font-size: 1rem;
    font-weight: bold;
    color: $bg;
    letter-spacing: 0.0625rem;
    margin-bottom: 1.25rem;
  }

  &__list {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  &__item {
    display: block;
    text-decoration: none;
    color: $bg;
    padding: 0.3125rem;
    transition: all 0.4s ease;
    font-size: 1rem;
    border-radius: 0.625rem 0.25rem;

    &:hover {
      background-color: $bg;
      color: $header-bg;
    }
  }

  &__line {
    height: 2px;
    background-color: $bg;
  }

  &__social-container {
    text-align: center;
    margin: 1.25rem 0 0.625rem 0;
  }

  &__social {
    display: flex;
    gap: 1.25rem;
    justify-content: center;
    margin-bottom: 0.9375rem;
  }

  &__social-link {
    text-decoration: none;
    color: $bg;
    padding: 0.7125rem;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.4s ease;
    font-size: 1rem;
    border-radius: 0.625rem 0.25rem;

    &:hover {
      background-color: $bg;
      color: $header-bg;
    }
  }

  /* MEDIA QUERIES */
  @media (min-width: 576px) and (max-width: 767.98px) {
    padding: 2.5rem 0 1.25rem 0;

    &__title {
      font-size: 0.875rem;
      margin-bottom: 0.9375rem;
    }
    &__item {
      font-size: 0.9rem;
      padding: 0.25rem;
    }
    &__social {
      gap: 0.9375rem;
    }
    &__social-link {
      padding: 0.6rem;
      font-size: 0.9rem;
    }
  }

  @media (max-width: 576px) {
    padding: 1.875rem 0 0.9375rem 0;

    &__title {
      font-size: 0.875rem;
      margin-bottom: 0.9375rem;
      text-align: center;
    }
    &__item {
      font-size: 0.85rem;
      padding: 0.25rem;
      text-align: center;
    }
    &__social {
      gap: 0.625rem;
      margin-bottom: 0.625rem;
    }
    &__social-link {
      padding: 0.5rem;
      font-size: 0.85rem;
    }
  }
}
</style>
