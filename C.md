# PyMethodDef
https://realpython.com/build-python-c-extension-module/
https://github.com/tensorflow/tensorflow/blob/7afd7639396a7110d6d960d7b47ad7786988427a/tensorflow/python/eager/pywrap_tensor.cc

```python
// Function `_copy_to_device`.
static PyObject* EagerTensor_copy_to_device(EagerTensor* self, PyObject* args,
                                            PyObject* kwds) {
  if (!_PyArg_NoKeywords("copy_to_device", kwds)) return nullptr;

  const char* device_name = nullptr;
  if (!PyArg_ParseTuple(args, "O&:copy_to_device", ConvertDeviceName,
                        &device_name)) {
    return nullptr;
  }

  // Note that this is a shallow copy and will share the underlying buffer
  // if copying to the same device.
  TFE_TensorHandle* handle = TFE_TensorHandleCopyToDevice(
      self->handle, GetContextHandle(self->context), device_name,
      &self->status);
  if (MaybeRaiseExceptionFromTFStatus(&self->status, PyExc_RuntimeError)) {
    // Cleanup self->status before returning.
    self->status.status = tensorflow::Status::OK();
    return nullptr;
  }

  return EagerTensorFromHandle(handle);
}
```