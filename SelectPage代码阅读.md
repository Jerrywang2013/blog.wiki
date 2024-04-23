### ` $.fn.selectPage = Plugin`   
依赖JQuery，$.fn是Jquery对象的原型，这里在jquery对象的原型对象上挂一个selectPage之后，对于所有Jquery对象都可以调用selectPage方法来产生下拉控件功能。

全局配置选项
var defaults = {
    <br>
    data: undefined,      <br>
   
    lang: 'cn',    <br>
    <br>
    multiple: false,  
       <br>
    pagination: true,
        <br>
    dropButton: true,
       <br>
    listSize: 10,
        <br>
    multipleControlbar: true,
        <br>
    maxSelectLimit: 0,
       <br>
    selectToCloseList: false,
        <br>
    initRecord: undefined,
        <br>
    dbTable: 'tbl',
        <br>
    keyField: 'id',
       <br>
    showField: 'name',
        <br>
    searchField: undefined,
        <br>
    andOr: 'AND',
        <br>
    orderBy: false,
        <br>
    pageSize: 10,
       <br>
    params: undefined,
        <br>
    formatItem: undefined,
       <br>
    autoFillResult: false,
       <br>
    autoSelectFirst: false,
       <br>
    noResultClean: true,
        <br>
    selectOnly: false,
        <br>
    inputDelay: 0.5,
        <br>
    eSelect: undefined,
      <br>
    eOpen: undefined,
        <br>
    eAjaxSuccess: undefined,
        <br>
    eTagRemove: undefined,
        <br>
    eClear: undefined
  }

