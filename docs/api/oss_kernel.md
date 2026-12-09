# oss_kernel

출처: `face_fcs_functionlist_R2_impl/oss/operarting_system_management/oss_kernel.h`

```c
typedef void (*FaceTaskFn)(FaceContext*);
void oss_kernel_init(FaceContext* ctx);
bool oss_kernel_add_task(const char* name, FaceTaskFn fn, uint32_t period_us, uint8_t priority);
void oss_kernel_step(FaceContext* ctx);
```
