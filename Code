const WEB_APP_URL = 'YOUR_WEB_APP_URL';

form.addEventListener('submit', function (e) {
  e.preventDefault();
  submitBtn.disabled = true;
  statusDiv.textContent = 'جارٍ الإرسال...';
  statusDiv.className = '';

  const formData = {
    name: document.getElementById('name').value,
    id: document.getElementById('id').value,
    email: document.getElementById('email').value,
    mobile: document.getElementById('mobile').value,
    image: selectedImageData
  };

  fetch(WEB_APP_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'text/plain;charset=utf-8' },
    body: JSON.stringify(formData)
  })
    .then(res => res.json())
    .then(data => {
      if (data.success) {
        statusDiv.textContent = data.message;
        statusDiv.className = 'success';
        form.reset();
        selectedImageData = null;
        previewImg.style.display = 'none';
        previewImg.src = '';
      } else {
        throw new Error(data.message || 'فشل الحفظ.');
      }
      submitBtn.disabled = false;
    })
    .catch(err => {
      statusDiv.textContent = 'خطأ: ' + err.message;
      statusDiv.className = 'error';
      submitBtn.disabled = false;
    });
});
