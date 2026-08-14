<template>
  <div style="padding: 20px;">
    <h1>お酒の記録一覧</h1>

    <!-- 登録フォーム -->
    <form @submit.prevent="addSake" style="margin-bottom: 30px; padding: 15px; border: 1px solid #ccc;">
      <h3>新しく登録する</h3>
      <div style="margin-bottom: 10px;">
        <input v-model="form.name" placeholder="お酒の名前 (必須)" required />
      </div>
      <div style="margin-bottom: 10px;">
        <input v-model="form.type" placeholder="種類（日本酒など） (必須)" required />
      </div>
      <div style="margin-bottom: 10px;">
        <input type="number" v-model="form.rating" placeholder="評価(1-5)" min="1" max="5" required />
      </div>
      <div style="margin-bottom: 10px;">
        <input v-model="form.memo" placeholder="メモ・感想" />
      </div>
      <button type="submit">登録する</button>
    </form>

    <!-- 一覧表示部分（削除ボタンを追加） -->
    <ul v-if="sakes && sakes.length > 0">
      <li v-for="sake in sakes" :key="sake.id" style="margin-bottom: 10px;">
        <strong>{{ sake.name }}</strong> ({{ sake.type }})
        - 評価: {{ sake.rating }} 
        - メモ: {{ sake.memo }}
        
        <!-- 削除ボタン -->
        <button @click="deleteSake(sake.id)" style="margin-left: 15px; color: red;">削除</button>
      </li>
    </ul>
    <p v-else>データがありません。</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// 一覧データの取得
const { data: sakes, refresh } = await useFetch('http://localhost:8080/api/sakes')

// フォーム入力用のデータ
const form = ref({
  name: '',
  type: '',
  rating: 5,
  memo: ''
})

// 登録処理
const addSake = async () => {
  try {
    await $fetch('http://localhost:8080/api/sakes', {
      method: 'POST',
      body: form.value
    })
    form.value = { name: '', type: '', rating: 5, memo: '' }
    refresh()
  } catch (error) {
    console.error('登録に失敗しました:', error)
  }
}

// 削除処理を追加
const deleteSake = async (id) => {
  // 誤操作防止のための確認ダイアログ
  if (!confirm('本当に削除しますか？')) {
    return
  }
  
  try {
    // DELETEリクエストでバックエンドにIDを指定して送信
    await $fetch(`http://localhost:8080/api/sakes/${id}`, {
      method: 'DELETE'
    })
    
    // 成功したら一覧データを再取得して画面を更新
    refresh()
  } catch (error) {
    console.error('削除に失敗しました:', error)
  }
}
</script>