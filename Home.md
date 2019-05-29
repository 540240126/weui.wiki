Welcome to the weui wiki!

```
<template functional>
  <div class="modal-mask" v-show="data.attrs.value">
    <div class="modal-container" :style="props.dialogStyle">
      <div class="modal-title">
        <span>{{props.title}}</span>
        <a class="closed_link" @click="parent[data.model.expression] = false">
          <i class="icon iconfont icon-closed"></i>
        </a>
      </div>
      <div class="modal-body">
        <slot name="body"></slot>
      </div>
      <div class="modal-foot">
        <slot name="footer"></slot>
      </div>
    </div>
  </div>
</template>

```
