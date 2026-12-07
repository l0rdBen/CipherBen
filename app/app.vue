<template>
  <div class="min-h-screen bg-gray-900 text-white">
    <header class="px-4 pt-10 pb-6 text-center sm:pt-14">
      <h1 class="text-4xl font-bold tracking-tight text-emerald-400 sm:text-5xl">
        CipherBen
      </h1>
      <p class="mx-auto mt-3 max-w-md text-base text-gray-300 sm:text-lg">
        A browser-based toolkit for encrypting, decrypting, and hashing — no server required.
      </p>
    </header>

    <main class="mx-auto grid max-w-4xl gap-4 px-4 pb-12 sm:grid-cols-3 sm:gap-6">
      <article
        class="rounded-xl border border-gray-700 bg-gray-800/60 p-5 transition hover:border-emerald-500/50"
      >
        <h2 class="text-lg font-semibold text-emerald-300">Encrypt</h2>
        <p class="mt-2 text-sm text-gray-400">
          Turn plaintext into ciphertext with a key you choose.
        </p>
      </article>

      <article
        class="rounded-xl border border-gray-700 bg-gray-800/60 p-5 transition hover:border-emerald-500/50"
      >
        <h2 class="text-lg font-semibold text-emerald-300">Decrypt</h2>
        <p class="mt-2 text-sm text-gray-400">
          Recover the original message when you have the right key.
        </p>
      </article>

      <article
        class="rounded-xl border border-gray-700 bg-gray-800/60 p-5 transition hover:border-emerald-500/50"
      >
        <h2 class="text-lg font-semibold text-emerald-300">Hash</h2>
        <p class="mt-2 text-sm text-gray-400">
          Create a one-way fingerprint of any text for integrity checks.
        </p>
      </article>
    </main>
  </div>
</template>
