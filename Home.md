<h3>如何动态改变微信title</h3>
<p style="color:#ccc">关键词：微信</p>
<code>
		var $body = $('body');
    document.title = '五班老同学（35）';
    var $iframe = $("<iframe style='display:none;' src='/favicon.ico'></iframe>");
    $iframe.on('load',function() {
        setTimeout(function() {
            $iframe.off('load').remove();
        }, 0);
    }).appendTo($body);
</code>

<h3>判断是否是微信环境</h3>
<p style="color:#ccc">关键词：微信</p>
<code>
    function isWeChat(){
        this.ua = navigator.userAgent.toLowerCase();
        return this.ua.match(/MicroMessenger/i) == 'micromessenger'?true:false;
    }
</code>
