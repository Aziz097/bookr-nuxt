<template>
  <NuxtLayout name="admin-dashboard">
    <div class="flex flex-col gap-6 max-w-4xl mx-auto">
      
      <div class="flex items-center gap-4">
        <NuxtLink to="/admin/catalogs">
          <BaseButton variant="noShadow" size="icon" class="rounded-full !w-10 !h-10 border-2 hover:-translate-x-1 shadow-[2px_2px_0_0_#000]">
            <Icon name="lucide:arrow-left" class="w-5 h-5" />
          </BaseButton>
        </NuxtLink>
        <h2 class="font-space font-black text-2xl">Tambah Katalog Baru</h2>
      </div>

      <!-- Form Card -->
      <div class="bg-white border-2 border-border p-6 md:p-8 rounded-base shadow-[6px_6px_0_0_#000] flex flex-col gap-6">
        
        <div class="flex flex-col gap-2">
          <label class="font-bold text-sm">Nama Layanan *</label>
          <input type="text" placeholder="Gunakan nama yang jelas" class="w-full border-2 border-border rounded-base p-3 outline-none focus:ring-2 focus:ring-[#dbfd00] shadow-[inset_2px_2px_0_0_rgba(0,0,0,0.1)] font-medium" />
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="flex flex-col gap-2">
            <label class="font-bold text-sm">Harga (Rp) *</label>
            <input type="number" placeholder="250000" class="w-full border-2 border-border rounded-base p-3 outline-none focus:ring-2 focus:ring-[#dbfd00] font-medium" />
          </div>
          <div class="flex flex-col gap-2">
            <label class="font-bold text-sm">Durasi (Menit) *</label>
            <input type="number" placeholder="120" class="w-full border-2 border-border rounded-base p-3 outline-none focus:ring-2 focus:ring-[#dbfd00] font-medium" />
          </div>
        </div>

        <div class="flex flex-col gap-2">
          <label class="font-bold text-sm">Deskripsi Layanan</label>
          <textarea rows="4" placeholder="Jelaskan fasilitas yang pelanggan dapatkan..." class="w-full border-2 border-border rounded-base p-3 outline-none focus:ring-2 focus:ring-[#dbfd00] font-medium text-sm"></textarea>
        </div>

        <!-- Image Upload Mockup -->
        <div class="flex flex-col gap-2">
          <label class="font-bold text-sm">Foto Produk/Layanan</label>
          <div class="border-2 border-border border-dashed p-8 rounded-base flex flex-col justify-center items-center text-center bg-slate-50 gap-2 cursor-pointer hover:bg-slate-100 transition-colors">
            <div class="w-12 h-12 bg-[#dbfd00] rounded-full flex items-center justify-center border-2 border-black shadow-[2px_2px_0_0_#000]">
              <Icon name="lucide:image-plus" class="w-6 h-6" />
            </div>
            <p class="font-bold text-sm">Klik untuk Unggah Gambar Thumbnail</p>
            <p class="text-xs opacity-70 font-medium font-mono">JPG, PNG / Max 3MB</p>
          </div>
        </div>

         <div class="flex flex-col gap-2">
          <label class="font-bold text-sm flex items-center gap-2">
             Status Aktif (Tampilkan Publik)
             <input type="checkbox" class="w-5 h-5 accent-[#dbfd00] border-2 border-black" checked />
          </label>
        </div>

        <!-- Submit Action -->
        <div class="border-t-2 border-border pt-6 mt-4 flex justify-end gap-4">
          <NuxtLink to="/admin/catalogs">
            <BaseButton color="white" class="h-12 w-32 shadow-[2px_2px_0_0_#000]">Batal</BaseButton>
          </NuxtLink>
           <NuxtLink to="/admin/catalogs">
             <BaseButton color="primary" class="h-12 w-48 font-black uppercase tracking-widest text-lg shadow-[4px_4px_0_0_#000]">Simpan</BaseButton>
           </NuxtLink>
        </div>
      </div>
    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
definePageMeta({ layout: false })
</script>
