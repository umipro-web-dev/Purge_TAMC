<template>
  <div class="big-title">
    <span class="title-text">部員管理・QRコード発行</span>
    <span class="title-description">部員の追加、削除やインポート、そしてQRコードの一括発行や個別発行はこちらから。</span>
    <USeparator class="separator" size="md" />
  </div>
  <span class="sm-title-text">部員データのインポート</span>
  <div class="file-upload-menu">
    <div class="file-input-wrapper">
      <UFileUpload v-model="userDataCsv" class="" accept="text/csv" />
      <span class="upload-description">所定のフォーマットで書かれたCSVファイルのみアップロード可能です。</span>
      <UButton color="neutral" variant="outline" size="lg" class="upload-button">アップロードする</UButton>
      
    </div>
  </div>
  <span class="sm-title-text">部員データ閲覧・編集</span>
  <div class="member-table">
    
  </div>


</template>

<script lang="ts" setup>

const userDataCsv = ref();

</script>

<style scoped>
.title-text {
  font-size: 3.5vw;
  display: block;
}

.sm-title-text {
  font-size: 2.5vw;
  display: block;
  margin-bottom: 2vh;
  margin-top: 5vh;
}

.title-description {
  font-size: 1.5vw;
  color: #90a1b9;
  display: block;
  margin-top: 1.5vh;
}

.file-input-wrapper {
  width: 50vw;
}


.file-upload-menu {
  width: 100%;
  display: flex;
  justify-content: center;
}

.separator {
  margin: 3vh 0;
  display: block;
}

.upload-description {
  font-size: 1.2vw;
  color: #90a1b9;
  display: block;
  margin-top: 1vh;
  text-align: center;
}

.upload-button {
  margin-top: 2vh;
  margin-left: 70%;
  display: block;


}
</style>