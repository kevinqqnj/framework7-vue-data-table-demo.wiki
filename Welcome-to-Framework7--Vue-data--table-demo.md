# Tips:

### closeByBackdropClick not working in 2.0.6
dialog 点击外面不会自动关闭, temp fix:
 /node_modules/framework7/dist/framework7.esm.bundle.js
```
var Dialog = {
  closeByBackdropClick: true,
```

### popover default set class="popover-close"
popover 点击后自动关闭
 /node_modules/framework7/dist/framework7.esm.bundle.js
```
renderItem(item, index) {
    const ss = this;
    if (ss.params.renderItem) return ss.params.renderItem.call(ss, item, index);
    let itemHtml;
    if (item.isLabel) {
      itemHtml = `<li class="item-divider">${item.groupLabel}</li>`;
    } else {
      itemHtml = `
        <li class="popover-close ${item.className || ''}">
```

### Smart Select
Note: the radio popover for Smart select will not closed after click, you need to click outside to close.
If you set class="popover-close", the value will not be selected!

### Form form-store-data
Note: F7 use input name to store/restore data, so make sure you add different names
```
<f7-list form form-store-data inline-labels no-hairlines-md id="demo-form">
  <f7-list-item>
                <f7-icon icon="fas fa-key" slot="media"></f7-icon>
                <f7-input type="password" placeholder="Input your pwd here" clear-button
                  validate pattern="[A-z0-9_]*" name="login.password"
                  :value="user.password" @input="user.password = $event.target.value" />
  </f7-list-item>
```

### v-model not working for \<f7-input>
see above w/a.
```
:value="user.password" @input="user.password = $event.target.value"
```