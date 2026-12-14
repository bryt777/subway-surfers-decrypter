<script setup lang="ts">
import { inject } from "@vercel/analytics";
import "vue-sonner/style.css";
import { toast } from "vue-sonner";

const { $pwa } = useNuxtApp();
const showCreatorWelcome = ref(false);

function closeCreatorWelcome() {
  if (import.meta.client) {
    localStorage.setItem("bryt_creator_welcome_seen", "1");
  }
  showCreatorWelcome.value = false;
}

onMounted(() => {
  inject(import.meta.env.VERCEL_ANALYTICS_ID);

  // Show the creator card only on the first launch of this installation.
  const hasSeenWelcome = localStorage.getItem("bryt_creator_welcome_seen");
  if (!hasSeenWelcome) {
    showCreatorWelcome.value = true;
  } else {
    // Show this short credit toast on every later app launch.
    toast("Create by tg @xchup", { duration: 3500 });
  }
});
</script>

<template>
  <NuxtPwaManifest />
  <Toaster />

  <div class="bg-background size-full">
    <NuxtLayout vaul-drawer-wrapper>
      <NuxtPage />
    </NuxtLayout>
  </div>

  <!-- First-launch creator welcome -->
  <div
    v-if="showCreatorWelcome"
    class="fixed inset-0 z-[100] flex items-center justify-center bg-black/70 p-5 backdrop-blur-sm"
  >
    <section
      class="w-full max-w-sm rounded-2xl border bg-background p-6 text-center shadow-2xl"
      role="dialog"
      aria-modal="true"
      aria-labelledby="creator-title"
    >
      <div class="mx-auto mb-4 flex size-16 items-center justify-center rounded-full bg-primary/10 text-2xl font-bold text-primary">
        B
      </div>
      <h2 id="creator-title" class="text-2xl font-bold">About the Creator</h2>
      <p class="mt-2 text-lg font-semibold">BRYT</p>
      <p class="mt-1 text-sm text-muted-foreground">Developer &amp; Creator</p>
      <p class="mt-4 text-sm leading-6 text-muted-foreground">
        Built with passion for the Subway Surfers community. Thank you for using this application!
      </p>

      <a
        href="https://brytpvt.vercel.app"
        target="_blank"
        rel="noopener noreferrer"
        class="mt-5 inline-flex w-full items-center justify-center rounded-lg border px-4 py-3 text-sm font-semibold transition-colors hover:bg-muted"
      >
        Visit Creator Website
      </a>

      <button
        type="button"
        class="mt-3 w-full rounded-lg bg-primary px-4 py-3 text-sm font-semibold text-primary-foreground transition-opacity hover:opacity-90"
        @click="closeCreatorWelcome"
      >
        Get Started
      </button>
      <p class="mt-4 text-xs text-muted-foreground">Telegram: @xchup</p>
    </section>
  </div>

  <AlertDialog v-model:open="$pwa!.needRefresh">
    <AlertDialogContent>
      <AlertDialogHeader>
        <AlertDialogTitle>Update available</AlertDialogTitle>
        <AlertDialogDescription>
          A new update is available. Please refresh the page to get the latest
          version.
        </AlertDialogDescription>
      </AlertDialogHeader>
      <AlertDialogFooter>
        <AlertDialogCancel>Cancel</AlertDialogCancel>
        <AlertDialogAction @click="$pwa?.updateServiceWorker()"
          >Update</AlertDialogAction
        >
      </AlertDialogFooter>
    </AlertDialogContent>
  </AlertDialog>
</template>
