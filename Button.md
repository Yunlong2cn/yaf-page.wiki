```
return Page::content(function(Content $content) {
    $content->title('时间线')
    ->header('时间线')
    ->description('展示时间线示例')
    ->row(new Button('测试', 'default'));
});
```