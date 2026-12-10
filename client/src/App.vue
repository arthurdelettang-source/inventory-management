<template>
  <div class="app">
    <!--
      Backdrop is only painted by CSS on phones (<640px): everywhere else it
      stays `display:none` even though it's in the DOM, so it never catches
      clicks on tablet/desktop where an expanded sidebar pushes the content
      instead of overlaying it.
    -->
    <div
      v-if="!sidebarCollapsed"
      class="sidebar-backdrop"
      @click="sidebarCollapsed = true"
    ></div>

    <aside id="app-sidebar" class="sidebar" :class="{ collapsed: sidebarCollapsed }">
      <div class="sidebar-logo">
        <div class="logo-mark" aria-hidden="true">{{ companyInitial }}</div>
        <div class="logo-text">
          <h1>{{ t('nav.companyName') }}</h1>
          <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
        </div>
      </div>

      <nav class="sidebar-nav">
        <!--
          Active state relies on vue-router's own `router-link-active` /
          `router-link-exact-active` classes instead of a manual
          `$route.path === ...` check. Routes here are flat siblings (no
          nesting), so for every item except "/" the two classes always
          agree; "/" only gets `exact-active` on an exact match, which is
          what we want (it shouldn't also look "active" while the
          non-exact `active` class alone could wrongly match if routes
          were ever nested under "/").

          `title` gives sighted mouse users a tooltip once the rail is
          collapsed; `.nav-label` stays in the DOM for screen readers but is
          visually hidden by CSS when collapsed, instead of being removed.
        -->
        <router-link
          v-for="item in navItems"
          :key="item.path"
          :to="item.path"
          class="nav-item"
          :title="t(item.labelKey)"
        >
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" width="20" height="20" aria-hidden="true">
            <path :d="item.icon" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          <span class="nav-label">{{ t(item.labelKey) }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <button
          class="sidebar-toggle"
          type="button"
          @click="toggleSidebar"
          aria-controls="app-sidebar"
          :aria-expanded="!sidebarCollapsed"
          :aria-label="t(sidebarCollapsed ? 'nav.expandSidebar' : 'nav.collapseSidebar')"
          :title="t(sidebarCollapsed ? 'nav.expandSidebar' : 'nav.collapseSidebar')"
        >
          <svg
            class="toggle-icon"
            :class="{ 'is-collapsed': sidebarCollapsed }"
            viewBox="0 0 24 24"
            fill="none"
            width="18"
            height="18"
            aria-hidden="true"
          >
            <path d="M15 6l-6 6 6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          <span class="nav-label">{{ t(sidebarCollapsed ? 'nav.expandSidebar' : 'nav.collapseSidebar') }}</span>
        </button>
      </div>
    </aside>

    <div class="app-main" :class="{ 'sidebar-expanded': !sidebarCollapsed }">
      <header class="top-header">
        <h2 class="page-title">{{ currentPageTitle }}</h2>
        <div class="header-right">
          <LanguageSwitcher />
          <ProfileMenu
            @show-profile-details="showProfileDetails = true"
            @show-tasks="showTasks = true"
          />
        </div>
      </header>

      <FilterBar />

      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const route = useRoute()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Sidebar collapse state. Below 1024px the rail starts collapsed
    // (icons only); at/above it starts expanded. Reading `.matches`
    // synchronously here (this file only ever runs in the browser, no
    // SSR) avoids a flash of the wrong state before the first paint.
    const collapseMediaQuery = window.matchMedia('(max-width: 1023px)')
    const sidebarCollapsed = ref(collapseMediaQuery.matches)

    // When the viewport crosses the 1024px line, reset to that
    // breakpoint's default - this intentionally overrides any manual
    // toggle the user made at the previous size, per spec.
    const handleBreakpointChange = (event) => {
      sidebarCollapsed.value = event.matches
    }

    onMounted(() => {
      collapseMediaQuery.addEventListener('change', handleBreakpointChange)
    })

    onUnmounted(() => {
      collapseMediaQuery.removeEventListener('change', handleBreakpointChange)
    })

    const toggleSidebar = () => {
      sidebarCollapsed.value = !sidebarCollapsed.value
    }

    // Sidebar nav entries. `icon` is a single SVG path's `d` attribute
    // (24x24 viewBox) so the template can render one generic <svg><path/>
    // per item instead of six hand-written icon blocks.
    const navItems = [
      { path: '/', labelKey: 'nav.overview', icon: 'M3 10.5 12 3l9 7.5M5 9.5V20a1 1 0 0 0 1 1h4v-6h4v6h4a1 1 0 0 0 1-1V9.5' },
      { path: '/inventory', labelKey: 'nav.inventory', icon: 'M3 7l9-4 9 4-9 4-9-4Zm0 0v10l9 4 9-4V7M12 11v10' },
      { path: '/orders', labelKey: 'nav.orders', icon: 'M9 3h6a1 1 0 0 1 1 1v1h2a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1h2V4a1 1 0 0 1 1-1ZM8 11h8M8 15h8M8 7h8' },
      { path: '/spending', labelKey: 'nav.finance', icon: 'M4 20V10M10 20V4M16 20v-7M21 20H3' },
      { path: '/demand', labelKey: 'nav.demandForecast', icon: 'M3 17l6-6 4 4 8-8M15 7h6v6' },
      { path: '/reports', labelKey: 'nav.reports', icon: 'M7 3h10a1 1 0 0 1 1 1v16a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1ZM9 8h6M9 12h6M9 16h4' }
    ]

    // Page title shown in the sticky header, derived from the active nav item
    const currentPageTitle = computed(() => {
      const match = navItems.find(item => item.path === route.path)
      return match ? t(match.labelKey) : ''
    })

    // Compact mark shown instead of the full wordmark when the rail is collapsed
    const companyInitial = computed(() => t('nav.companyName').charAt(0))

    // Re-collapse the rail after navigating while below 1024px. In that
    // range an expanded rail either overlays (phones, <640px) or pushes
    // (tablets) the content, so returning to the icon-only rail after a
    // click keeps the pattern consistent; the persistent desktop sidebar
    // (>=1024px) is left exactly as the user set it.
    watch(() => route.path, () => {
      if (collapseMediaQuery.matches) {
        sidebarCollapsed.value = true
      }
    })

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(loadTasks)

    return {
      t,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask,
      sidebarCollapsed,
      toggleSidebar,
      navItems,
      currentPageTitle,
      companyInitial
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Design tokens -------------------------------------------------------- */
:root {
  /* Colors (existing slate/blue palette, now named) */
  --slate-900: #0f172a;
  --slate-800: #1e293b;
  --slate-700: #334155;
  --slate-500: #64748b;
  --slate-200: #e2e8f0;
  --slate-100: #f1f5f9;
  --slate-50: #f8fafc;
  --blue-600: #2563eb;
  --blue-50: #eff6ff;

  /* Status colors already used by the badges elsewhere in the app */
  --status-green: #059669;
  --status-blue: #2563eb;
  --status-yellow: #d97706;
  --status-red: #dc2626;

  /* Spacing scale: 4 / 8 / 12 / 16 / 24 / 32px */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;

  --radius-control: 8px;
  --radius-card: 12px;
  --shadow-card: 0 1px 3px 0 rgba(15, 23, 42, 0.06), 0 1px 2px -1px rgba(15, 23, 42, 0.06);

  --sidebar-width: 240px;
  --sidebar-collapsed-width: 72px;
  --header-height: 56px;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: var(--slate-50);
  color: #1e293b;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* App shell -------------------------------------------------------------- */
.app {
  display: flex;
  min-height: 100vh;
}

/* Hidden by default; only painted on phones (<640px) via the media query
   below, so it can never intercept clicks on tablet/desktop. */
.sidebar-backdrop {
  display: none;
}

.sidebar {
  width: var(--sidebar-collapsed-width);
  flex-shrink: 0;
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  background: var(--slate-900);
  color: #cbd5e1;
  z-index: 900;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
  transition: width 0.2s ease;
}

.sidebar:not(.collapsed) {
  width: var(--sidebar-width);
}

.sidebar-logo {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-4);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  min-height: 72px;
}

.logo-mark {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  border-radius: var(--radius-control);
  background: var(--blue-600);
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.875rem;
}

.logo-text {
  min-width: 0;
}

.sidebar-logo h1 {
  font-size: 1.125rem;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: -0.025em;
  white-space: nowrap;
}

.sidebar-subtitle {
  display: block;
  margin-top: var(--space-1);
  font-size: 0.75rem;
  color: #94a3b8;
  white-space: nowrap;
}

/* Collapsed rail: hide the wordmark/subtitle, keep only the compact mark */
.sidebar.collapsed .sidebar-logo {
  justify-content: center;
}

.sidebar.collapsed .logo-text {
  display: none;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-4);
  flex: 1;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  border-radius: var(--radius-control);
  color: #cbd5e1;
  text-decoration: none;
  font-weight: 500;
  font-size: 0.875rem;
  transition: background-color 0.15s ease, color 0.15s ease;
  border-left: 3px solid transparent;
}

.nav-icon {
  flex-shrink: 0;
}

.nav-item:hover {
  background: var(--slate-800);
  color: #ffffff;
}

/* Both classes are styled identically: every route here is a flat sibling
   route (no nesting), so `router-link-active` and `router-link-exact-active`
   always agree in practice. Kept as two selectors to match vue-router's
   actual behavior rather than re-deriving it manually. This highlight is
   icon + background only, so it stays visible once the rail is collapsed
   and the text label disappears. */
.nav-item.router-link-active,
.nav-item.router-link-exact-active {
  background: var(--slate-800);
  color: #ffffff;
  border-left-color: var(--blue-600);
}

/* Collapsed rail: center icons and visually hide (not remove) the text
   label so screen readers still announce it; `title` on the link covers
   sighted mouse users. Also used for the toggle button's label below. */
.sidebar.collapsed .nav-item {
  justify-content: center;
  padding: var(--space-3);
}

.sidebar.collapsed .nav-label {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

.sidebar-footer {
  padding: var(--space-4);
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.sidebar-toggle {
  width: 100%;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: var(--radius-control);
  color: #cbd5e1;
  font-family: inherit;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.sidebar-toggle:hover {
  background: var(--slate-800);
  color: #ffffff;
}

.sidebar.collapsed .sidebar-toggle {
  justify-content: center;
  padding: var(--space-3);
}

.toggle-icon {
  flex-shrink: 0;
  transition: transform 0.2s ease;
}

/* Rotated so the chevron points the direction the rail will expand to */
.toggle-icon.is-collapsed {
  transform: rotate(180deg);
}

.app-main {
  flex: 1;
  min-width: 0;
  margin-left: var(--sidebar-collapsed-width);
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  transition: margin-left 0.2s ease;
}

.app-main.sidebar-expanded {
  margin-left: var(--sidebar-width);
}

/* Respect reduced-motion preferences for the width/margin animation */
@media (prefers-reduced-motion: reduce) {
  .sidebar,
  .app-main,
  .toggle-icon {
    transition: none;
  }
}

/* Phones (<640px): keep the icon rail (never hide navigation entirely).
   If the user expands it here, overlay the content with a backdrop
   instead of pushing .app-main over - so .sidebar-expanded's margin-left
   bump is cancelled back down to the rail width, and the backdrop (hidden
   everywhere else) is painted so tapping outside collapses it again. */
@media (max-width: 639px) {
  .app-main.sidebar-expanded {
    margin-left: var(--sidebar-collapsed-width);
  }

  .sidebar:not(.collapsed) {
    box-shadow: var(--shadow-card);
  }

  .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.5);
    /* Above the content, below the sidebar (900) and dropdowns/modals (1000+) */
    z-index: 890;
  }
}

.top-header {
  height: var(--header-height);
  background: #ffffff;
  border-bottom: 1px solid var(--slate-200);
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 var(--space-6);
  position: sticky;
  top: 0;
  z-index: 50;
}

.page-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--slate-900);
  letter-spacing: -0.025em;
}

.header-right {
  display: flex;
  align-items: center;
  gap: var(--space-3);
}

.main-content {
  flex: 1;
  max-width: 1600px;
  width: 100%;
  margin: 0 auto;
  padding: var(--space-6);
}

/* Shared page styles ------------------------------------------------------ */
.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--slate-900);
  margin-bottom: var(--space-1);
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--slate-500);
  font-size: 0.875rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--space-6);
  margin-bottom: var(--space-6);
}

.stat-card {
  background: white;
  padding: var(--space-4);
  border-radius: var(--radius-card);
  border: 1px solid var(--slate-200);
  box-shadow: var(--shadow-card);
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.stat-label {
  color: var(--slate-500);
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: var(--space-2);
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: var(--slate-900);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: #ea580c;
}

.stat-card.success .stat-value {
  color: var(--status-green);
}

.stat-card.danger .stat-value {
  color: var(--status-red);
}

.stat-card.info .stat-value {
  color: var(--status-blue);
}

.card {
  background: white;
  border-radius: var(--radius-card);
  padding: var(--space-4);
  border: 1px solid var(--slate-200);
  box-shadow: var(--shadow-card);
  margin-bottom: var(--space-6);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-3);
  border-bottom: 1px solid var(--slate-200);
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--slate-900);
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--slate-50);
  border-top: 1px solid var(--slate-200);
  border-bottom: 1px solid var(--slate-200);
}

th {
  text-align: left;
  padding: var(--space-2) var(--space-3);
  font-weight: 600;
  color: var(--slate-700);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: var(--space-2) var(--space-3);
  border-top: 1px solid var(--slate-100);
  color: #334155;
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--slate-50);
}

.badge {
  display: inline-block;
  padding: var(--space-1) var(--space-3);
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: #d1fae5;
  color: #065f46;
}

.badge.warning {
  background: #fed7aa;
  color: #92400e;
}

.badge.danger {
  background: #fecaca;
  color: #991b1b;
}

.badge.info {
  background: #dbeafe;
  color: #1e40af;
}

.badge.increasing {
  background: #d1fae5;
  color: #065f46;
}

.badge.decreasing {
  background: #fecaca;
  color: #991b1b;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: #fecaca;
  color: #991b1b;
}

.badge.medium {
  background: #fed7aa;
  color: #92400e;
}

.badge.low {
  background: #dbeafe;
  color: #1e40af;
}

.loading {
  text-align: center;
  padding: var(--space-8);
  color: var(--slate-500);
  font-size: 0.875rem;
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: var(--space-4);
  border-radius: var(--radius-control);
  margin: var(--space-4) 0;
  font-size: 0.875rem;
}
</style>
