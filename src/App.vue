<template>
  <header
    v-if="route.path !== '/tools'"
    class="d-flex flex-wrap m-3 px-3 pt-0 sticky-top border-bottom z-3"
    :class="{ 'dark-mode': ui.isDark }"
  >
    <a
      href="/"
      id="no-deco"
      class="d-flex align-items-center"
    >
      <h1
        class="fw-light py-2 mb-1 fs-2"
        id="no-deco"
        :class="{ 'dark-mode': ui.isDark }"
      >
        Stephen
        <span class="fw-medium">Johnson Tseu</span>
      </h1>
    </a>

    <a
      class="hamburger ms-auto my-auto"
      :class="{ 'hamburger--active': showMenu }"
      @click.prevent="showMenu = !showMenu"
      @onclick="rememberScrollPosition"
    >
      <span class="hamburger_line"></span>
      <span class="hamburger_line"></span>
      <span class="hamburger_line"></span>
    </a>
  </header>
  <div :class="{ 'dark-mode': ui.isDark }">
    <!-- Every page except Classes and Tools (which have their own logins) is private -->
    <SiteLock
      v-if="siteLocked && !showMenu"
      class="mx-4 mb-2 px-2"
      @unlocked="unlocked = true"
    />
    <RouterView
      v-else
      v-slot="{ Component }"
    >
      <Transition
        name="slide-fade"
        appear
      >
        <Component
          :is="Component"
          v-if="!showMenu"
          class="mx-4 mb-2 px-2"
          id="router"
        />
      </Transition>
    </RouterView>
    <Transition
      name="slide-fade"
      appear
    >
      <MenuView
        v-if="showMenu"
        class="mx-4 mb-2 px-2"
        id="menu"
        :class="{ 'dark-mode': ui.isDark }"
      />
    </Transition>
  </div>
</template>

<script setup>
import { ref, watch, computed } from "vue";
import { RouterView, useRoute } from "vue-router";
import MenuView from "@/views/MenuView.vue";
import SiteLock from "@/components/SiteLock.vue";
import { useUIStore } from "@/stores/ui";
import { getRole } from "@/composables/auth";

const showMenu = ref(false);
const route = useRoute();
const ui = useUIStore();

// Pages that stay reachable without the site password
const OPEN_ROUTES = ["/classes", "/tools"];
const unlocked = ref(getRole() === "admin");
const siteLocked = computed(() =>
  route.matched.length > 0 && !OPEN_ROUTES.includes(route.path) && !unlocked.value
);

window.addEventListener("focus", () => {
  if (route.path === "/tools") {
    document.title = "Tools";
  } else {
    document.title = "Stephen Johnson Tseu";
  }
});

const removeMenu = () => {
  showMenu.value = false;
};

watch(
  () => route.path,
  () => {
    removeMenu();
  }
);

watch(
  () => ui.isDark,
  (isDark) => {
    document.body.classList.toggle("dark-mode", isDark);
  },
  { immediate: true }
);
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Sora:wght@100..800&display=swap");

:root {
  /* Motion tokens (transitions skill) */
  --duration-quick: 150ms;
  --duration-fast: 250ms;
  --ease-smooth-out: cubic-bezier(0.22, 1, 0.36, 1);
  --ease-out: ease-out;

  --acc-expand: 250ms;
  --acc-collapse: 250ms;
  --acc-chevron: 250ms;
  --acc-ease: cubic-bezier(0.22, 1, 0.36, 1);
}
html,
body,
#app {
  font-family: "Sora", sans-serif;
  min-height: 100%;
}
/* Decorative overhang (e.g. the fanned date cards on the home page) must never add a sideways scrollbar */
#app {
  overflow-x: clip;
}

body {
  background-color: #f4f3f3 !important;
  color: #262526;
}

body.dark-mode {
  background-color: #191818 !important;
  color: #e7dfdf;
}

header {
  position: sticky;
  background-color: rgb(244, 244, 244, 0.4);
  backdrop-filter: blur(4px);
}

.dark-mode header {
  color: #e7dfdf;
}

#no-deco {
  color: #262526;
  text-decoration: none;
}

#no-deco .dark-mode {
  color: #e7dfdf;
  text-decoration: none;
}

h2 {
  font-size: 2.986rem !important;
}

h3 {
  font-size: 2.074rem !important;
}

h4 {
  font-size: 1.728rem !important;
}

h5 {
  font-size: 1.44rem !important;
}

h6 {
  font-size: 1.2rem !important;
}

li>a,
p>a {
  color: #262526 !important;
  transition: 200ms cubic-bezier(0.29, 0.57, 0.94, 0.61);
  text-decoration: underline;
}

li>a .dark-mode,
p>a .dark-mode {
  color: #e7dfdf !important;
  transition: 200ms cubic-bezier(0.29, 0.57, 0.94, 0.61);
  text-decoration: underline;
}

li>a:hover,
p>a:hover {
  background-position: 0 100%;
  background-repeat: repeat;
  transition: 200ms cubic-bezier(0.29, 0.57, 0.94, 0.61);
}

li>a:hover {
  background-image: url("data:image/svg+xml;charset=utf8,%3Csvg id='squiggle-link' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xmlns:ev='http://www.w3.org/2001/xml-events' viewBox='0 0 10 18'%3E%3Cstyle type='text/css'%3E.squiggle%7Banimation:shift .5s linear infinite;%7D@keyframes shift %7Bfrom %7Btransform:translateX(-10px);%7Dto %7Btransform:translateX(0);%7D%7D%3C/style%3E%3Cpath fill='none' stroke='inherit' stroke-width='0.8' class='squiggle' d='M0,17.5 c 2.5,0,2.5,-1.5,5,-1.5 s 2.5,1.5,5,1.5 c 2.5,0,2.5,-1.5,5,-1.5 s 2.5,1.5,5,1.5' /%3E%3C/svg%3E");
}

p>a:hover {
  border-bottom: none;
  text-decoration: none;
  background-image: url("data:image/svg+xml;charset=utf8,%3Csvg id='squiggle-link' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xmlns:ev='http://www.w3.org/2001/xml-events' viewBox='0 0 10 18'%3E%3Cstyle type='text/css'%3E.squiggle%7Banimation:shift .5s linear infinite;%7D@keyframes shift %7Bfrom %7Btransform:translateX(-10px);%7Dto %7Btransform:translateX(0);%7D%7D%3C/style%3E%3Cpath fill='none' stroke='black' stroke-width='1.4' class='squiggle' d='M0,17.5 c 2.5,0,2.5,-1.5,5,-1.5 s 2.5,1.5,5,1.5 c 2.5,0,2.5,-1.5,5,-1.5 s 2.5,1.5,5,1.5' /%3E%3C/svg%3E");
}

.text-muted .dark-mode {
  color: #e7dfdf;
}

.fs-7 {
  font-size: 0.8rem;
  font-style: italic;
}

.fs-8 {
  font-size: 0.6rem;
}

.hamburger {
  display: inline-flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  width: 30px;
  height: 20px;
  cursor: pointer;
  transition: all 0.4s ease-in-out;
}

.hamburger--active {
  transition: all 0.4s ease-in-out;

  span:nth-child(1) {
    transform: rotate(45deg) translate(6px, 7px);
  }

  span:nth-child(2) {
    visibility: hidden;
    transition: opacity 0.7s ease-in-out;
  }

  span:nth-child(3) {
    transform: rotate(-45deg) translate(6px, -7px);
  }
}

.hamburger_line {
  display: block;
  width: 100%;
  height: 2px;
  background: #333;
  transition: all 0.4s ease-in-out;
}

.dark-mode .hamburger_line {
  background: #e7dfdf;
}

.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.2s ease-out;
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateX(20px);
  opacity: 0;
}

#router .slide-fade-leave-from {
  transition: all 0.1s ease-out;
  transform: translateX(-20px);
}

#menu .slide-fade-enter-from {
  transition-delay: 0.4s;
}

#router .slide-fade-enter-from {
  transition: none;
  transition-delay: 0.2s;
}

.dark-mode,
.dark-mode .form-control,
.dark-mode .btn {
  background-color: #191818;
  color: #e7dfdf;
}

.dark-mode a {
  color: #e7dfdf;
}

.dark-mode .form-control,
.dark-mode .btn {
  border-color: #444;
}

.dark-mode .form-control::placeholder {
  color: #888;
}

.dark-mode .form-control:focus {
  border-color: #89c4ff00;
  box-shadow: 0 0 0 0.1rem rgba(255, 213, 0, 0.328);
  background-color: #191818;
  color: #e7dfdf;
}

.dark-mode .form-control:read-only {
  color: #7f7b7b;
}

/* text select color */
::-moz-selection {
  color: #fff;
  background: yellow;
}

.dark-mode .table {
  color: #e7dfdf;
}

.dark-mode .card,
.dark-mode .modal-content,
.dark-mode .dropdown-menu {
  background-color: #191818;
  color: #e7dfdf;
  border-color: #444;
}

.dark-mode .list-group-item {
  background-color: #191818;
  color: #e7dfdf;
  border-color: #444;
}

.dark-mode .form-select {
  background-color: #191818;
  color: #e7dfdf;
  border-color: #444;
}

/* Accordion expand (transitions.dev 21) */
.t-acc-head {
  background: none;
  border: 0;
  padding-left: 0;
  padding-right: 0;
  color: inherit;
}

.t-acc-chevron svg {
  width: 1.5rem;
  height: 1.5rem;
}

.t-acc-chevron path {
  fill: none;
  stroke: currentColor;
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
}

/* grid-template-rows 0fr → 1fr gives a clean height animation
   with no JS measurement; the inner element clips overflow. */
.t-acc-panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows var(--acc-collapse) var(--acc-ease);
}
.t-acc[data-open="true"] .t-acc-panel {
  grid-template-rows: 1fr;
  transition: grid-template-rows var(--acc-expand) var(--acc-ease);
}
.t-acc-panel-inner {
  overflow: hidden;
  opacity: 0;
  filter: blur(2px);
  transition:
    opacity var(--acc-collapse) var(--acc-ease),
    filter var(--acc-collapse) var(--acc-ease);
}
.t-acc[data-open="true"] .t-acc-panel-inner {
  opacity: 1;
  filter: blur(0);
  transition:
    opacity var(--acc-expand) var(--acc-ease),
    filter var(--acc-expand) var(--acc-ease);
}
/* Flip the chevron vertically to turn the "v" into a "^".
   scaleY(-1) about the centre passes through a flat line at
   the midpoint (same look as a `d:` path morph) but animates
   in every browser, unlike CSS `d:` morphing (Chromium only).
   The chevron path is symmetric about the 16x16 viewBox
   centre, so the flip lands exactly on the "^"; non-scaling
   -stroke keeps the stroke width constant through the flip. */
.t-acc-chevron {
  display: inline-flex;
  transform: scaleY(1);
  transform-origin: center;
  transition: transform var(--acc-chevron) var(--acc-ease);
}
.t-acc-chevron path { vector-effect: non-scaling-stroke; }
.t-acc[data-open="true"] .t-acc-chevron {
  transform: scaleY(-1);
}

@media (prefers-reduced-motion: reduce) {
  .t-acc-panel, .t-acc-panel-inner, .t-acc-chevron {
    transition: none !important;
  }
}
</style>
