# face_bus

출처: `face_fcs_functionlist_R2_impl/common/face_bus.h`

```c
void face_bus_init(void);
bool face_bus_publish(FaceTopic topic, uint64_t t_us, const void* data, size_t len);
bool face_bus_latest(FaceTopic topic, FaceMsg* out);
```
