javascript:(function(){
  var iframe = document.createElement('iframe');
  iframe.src = 'https://Frogieeisback-edu.zone.id/';
  iframe.frameBorder = '0';
  iframe.width = '100%';
  iframe.height = '100%';
  iframe.style.position = 'absolute';
  iframe.style.top = '0px';
  iframe.style.left = '0px';
  iframe.style.border = 'none';
  iframe.style.resizable = 'true';
  iframe.style.draggable = 'true';
  iframe.style.cursor = 'move';
  iframe.style.zIndex = '1000';
  iframe.style.overflow = 'auto';
  document.body.appendChild(iframe);
  iframe.addEventListener('mousedown', function(e) {
    var x = e.clientX;
    var y = e.clientY;
    var iframeRect = iframe.getBoundingClientRect();
    var iframeX = iframeRect.left;
    var iframeY = iframeRect.top;
    document.addEventListener('mousemove', function(e) {
      var newX = e.clientX;
      var newY = e.clientY;
      iframe.style.top = (iframeY + (newY - y)) + 'px';
      iframe.style.left = (iframeX + (newX - x)) + 'px';
      y = newY;
      x = newX;
    });
    document.addEventListener('mouseup', function() {
      document.removeEventListener('mousemove', arguments.callee);
      document.removeEventListener('mouseup', arguments.callee);
    });
  });
  iframe.addEventListener('mousewheel', function(e) {
    var iframeRect = iframe.getBoundingClientRect();
    var iframeX = iframeRect.left;
    var iframeY = iframeRect.top;
    var iframeWidth = iframeRect.width;
    var iframeHeight = iframeRect.height;
    if (e.deltaY > 0) {
      iframe.style.height = (iframeHeight - 10) + 'px';
    } else {
      iframe.style.height = (iframeHeight + 10) + 'px';
    }
  });
})();
