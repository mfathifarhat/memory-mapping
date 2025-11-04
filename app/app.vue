<template>
  <div>
    <div class="grid grid-cols-6 py-12">
      <div class="col-start-2 col-span-4">
        <h1 class="text-2xl font-bold">Memory Mapping pada Sistem Rekam Medis</h1>
        <p class="mt-4 font-medium text-gray-700">Memori 256 byte dengan ukuran 16 byte per page.</p>

        <hr class="my-4">

        <div class="mt-6 grid grid-cols-2 gap-6">
          <div class="col p-6 border-2 border-gray-200 rounded-xl">
            <div class="mb-4">
              <Input class="py-5" type="text" v-model="nama" placeholder="Nama Pasien" />
            </div>
            <div class="mb-4">
              <Input class="py-5" type="text" v-model="diagnosa" placeholder="Diagnosa" />
            </div>
            <Button size="sm" class="py-5 px-6" @click="simpanData()">Simpan Data</Button>
            <Button size="sm" class="py-5 px-6 ms-4" variant="destructive" @click="kosongkanMemory()">Kosongkan
              Memory</Button>
          </div>
          <div class="col p-6 border-2 border-gray-200 rounded-xl">
            <div class="mb-4">
              <Input class="py-5" type="text" v-model="keyword" placeholder="[Nama Pasien] atau [Logical Address]" />
            </div>
            <Button size="sm" class="py-5 px-6" @click="simpanData()">Cari address</Button>
            <Button size="sm" class="py-5 px-6 ms-4" @click="simpanData()">Cari data pasien</Button>
          </div>
        </div>


        <div class="mt-6 p-6 border-2 border-gray-200 rounded-xl">
          <h4 class="font-semibold">Informasi Data</h4>
          <p class="mt-4">Data Pasien :</p>
          <ul class="list-disc ms-5">
            <li>Nama : </li>
            <li>Keluhan : </li>
          </ul>
          <p class="mt-4">Logical Address : 0 - 29</p>
          <p class="">Physical Address : 0 - 29</p>
          <p class="">Page : 0 - 29</p>
          <p class="">Frame : 0 - 29</p>

        </div>

        <div class="mt-6 p-6 border-2 border-gray-200 rounded-xl">
          <h4 class="font-semibold">Page Table</h4>

          <Table class="mt-6">
            <TableHeader>
              <TableRow>
                <TableHead>Frame</TableHead>
                <TableHead>Page</TableHead>
                <TableHead>
                  Valid
                </TableHead>
                <TableHead>Value</TableHead>
              </TableRow>
            </TableHeader>
            <TableBody>
              <TableRow v-for="item in frames" :key="item.frame">
                <TableCell>{{ item.frame }}</TableCell>
                <TableCell>{{ item.page ?? '-' }}</TableCell>
                <TableCell>{{ item.page != null && logicalAddressSpace[item.page].data != null ? '1' : '0' }}</TableCell>
                <TableCell>{{ item.page != null && logicalAddressSpace[item.page].data != null ? logicalAddressSpace[item.page].data : '-' }}</TableCell>
              </TableRow>
            </TableBody>
          </Table>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Input } from "@/components/ui/input"
import { Button } from "./components/ui/button";
import {
  Table,
  TableBody,
  TableCaption,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table"

const nama = ref("")
const keyword = ref("")
const diagnosa = ref("")

const logicalAddressSpace = ref([
  { page: 0, data: null }, { page: 1, data: null }, { page: 2, data: null }, { page: 3, data: null }, { page: 4, data: null },
  { page: 5, data: null }, { page: 6, data: null }, { page: 7, data: null }, { page: 8, data: null }, { page: 9, data: null },
  { page: 10, data: null }, { page: 11, data: null }, { page: 12, data: null }, { page: 13, data: null }, { page: 14, data: null },
  { page: 15, data: null },
])

const frames = ref([
  { frame: 0, page: null }, { frame: 1, page: null }, { frame: 2, page: null }, { frame: 3, page: null }, { frame: 4, page: null },
  { frame: 5, page: null }, { frame: 6, page: null }, { frame: 7, page: null }, { frame: 8, page: null }, { frame: 9, page: null },
  { frame: 10, page: null }, { frame: 11, page: null }, { frame: 12, page: null }, { frame: 13, page: null }, { frame: 14, page: null },
  { frame: 15, page: null },
])

const mapping = ref([
  { physicalAddress: 0, data: null }
])

const disk = ref([
  { page: 0, data: 0 }
])

const pageTable = ref([

])

const dataMapping = ref([
])

const simpanData = () => {
  const listPageKosong = []
  const listFrameKosong = []

  const data = `${nama.value};${diagnosa.value}`
  const chunks = data.match(/.{1,16}/g)

  logicalAddressSpace.value.forEach((page) => {
    if (page.data == null && listPageKosong.length < chunks.length) {
      listPageKosong.push(page.page)
    }
  })

  frames.value.forEach((frame) => {
    if (frame.page == null && listFrameKosong.length < chunks.length) {
      listFrameKosong.push(frame.frame)
    }
  })

  if (listPageKosong.length < chunks.length) {
    while (listPageKosong.length < chunks.length) {
      const newPage = logicalAddressSpace.value[logicalAddressSpace.value.length - 1].page + 1
      logicalAddressSpace.value.push(
        {
          page: newPage,
          data: null,
        }
      )
      listPageKosong.push(newPage)
    }
  }

  if (listFrameKosong.length < chunks.length) {
    while (listFrameKosong.length < chunks.length) {
      listFrameKosong.push(pageTable.value[0].frame)

      pageTable.value.shift()
    }
  }


  console.log(logicalAddressSpace)
  console.log(frames)
  console.log(listFrameKosong)
  console.log(listPageKosong)
  console.log(chunks)
  console.log(pageTable.value)

  for (let i = 0; i < chunks.length; i++) {
    const page = logicalAddressSpace.value.find((item) => item.page == listPageKosong[i])
    if (page) page.data = chunks[i]

    const frame = frames.value.find((item) => item.frame == listFrameKosong[i])
    if (frame) frame.page = listPageKosong[i]

    pageTable.value.push({
      page: page.page,
      frame: frame.frame
    })
  }

  dataMapping.value.push({
    nama: nama.value,
    keluhan: keluhan.value,
    pages: listPageKosong
  })

}

const kosongkanMemory = () => {
  logicalAddressSpace.value = [
    { page: 0, data: null }, { page: 1, data: null }, { page: 2, data: null }, { page: 3, data: null }, { page: 4, data: null },
    { page: 5, data: null }, { page: 6, data: null }, { page: 7, data: null }, { page: 8, data: null }, { page: 9, data: null },
    { page: 10, data: null }, { page: 11, data: null }, { page: 12, data: null }, { page: 13, data: null }, { page: 14, data: null },
    { page: 15, data: null },
  ]

  frames.value = [
    { frame: 0, page: null }, { frame: 1, page: null }, { frame: 2, page: null }, { frame: 3, page: null }, { frame: 4, page: null },
    { frame: 5, page: null }, { frame: 6, page: null }, { frame: 7, page: null }, { frame: 8, page: null }, { frame: 9, page: null },
    { frame: 10, page: null }, { frame: 11, page: null }, { frame: 12, page: null }, { frame: 13, page: null }, { frame: 14, page: null },
    { frame: 15, page: null },
  ]

  pageTable.value = []
}

</script>
