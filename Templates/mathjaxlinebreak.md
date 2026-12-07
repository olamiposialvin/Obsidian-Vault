<%*
const t = setInterval(() => {
  if (window.MathJax?.startup?.document) {
    MathJax.startup.document.outputJax.options.displayOverflow = 'linebreak';
    MathJax.startup.document.outputJax.options.displayAlign = 'center';   
    clearInterval(t);
  }
}, 500);
%>