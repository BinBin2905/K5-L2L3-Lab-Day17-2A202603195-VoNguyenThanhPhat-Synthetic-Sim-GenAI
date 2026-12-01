# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, không thấy hiệu ứng mưa rõ; xe buýt nằm gần ngang đường nhưng không có xe con hay người khuất sau xe, mật độ rất thấp.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ mưa/mặt đường ướt và điều chỉnh người đi bộ băng ngang rõ trước đầu xe buýt thay vì đứng gần thân xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời tối, vệt mưa chưa rõ; xe buýt nằm gần ngang đường, cây xanh giao cắt một phần thân xe, mật độ thấp và thiếu xe con/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Tăng độ rõ của mưa, tránh để cây đâm xuyên thân xe buýt và đặt người đi bộ ở vị trí băng ngang phía trước xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Trời tối, mưa không nhìn thấy rõ; xe buýt nằm ngang đường tại ngã tư/đường phố nhưng thiếu xe con, thiếu người khuất và mật độ thấp.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` khớp sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Thêm hiệu ứng mưa rõ hơn, bổ sung xe con phía trước và đưa người đi bộ vào hướng băng ngang trước đầu xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trời tối, không thấy hạt mưa rõ; có xe buýt nằm ngang đường và `car #16` phía trước, nhưng người đi bộ đứng gần lề/đuôi xe và thiếu người khuất.
- Nhận xét nhãn: Box và mask của `bus #1`, `person` và `car #16` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ mưa hơn và chuyển người đi bộ sang băng ngang phía trước đầu xe buýt kèm thêm người khuất sau xe.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Trời tối, mưa chưa rõ; xe buýt nằm gần ngang đường, có một nhãn nhỏ (`vis=0.00`) bị che khuất một phần và mật độ phương tiện/người rất thấp.
- Nhận xét nhãn: Box và mask chính của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa, bổ sung xe con phía trước và điều chỉnh người đi bộ băng ngang rõ phía trước đầu xe buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Trời tối, không thấy mưa rõ; xe buýt nằm ngang đường trên mặt đường có ánh đèn phản chiếu, nhưng mật độ thấp và thiếu xe con/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, tăng mật độ xe/người và đặt người đi bộ băng ngang trước đầu xe buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Trời tối, mưa không rõ; có xe buýt nằm ngang đường và `car #12` bên trái, nhưng người đi bộ đứng gần thân xe và mật độ tổng thể còn thấp.
- Nhận xét nhãn: Box và mask của `bus #1`, `person #3` và `car #12` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ mưa, đặt `car` ở vị trí phía trước hợp lý hơn và đưa người đi bộ băng ngang rõ phía trước xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Khung cảnh tối như dưới hầm/khu vực có mái che và tường gạch, không thấy mưa rõ; mật độ thấp và thiếu xe con/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Kiểm tra lại vị trí spawn trên Town03 để cảnh ngoài trời thể hiện rõ mưa, bổ sung xe con và hướng băng ngang của người đi bộ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Trời tối, mưa chưa rõ; xe buýt nằm ngang đường cạnh tòa nhà, mật độ thấp và chưa có xe con phía trước hay người khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Tăng độ rõ của mưa, thêm xe con phía trước và chỉnh người đi bộ sang băng ngang trước đầu xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Trời tối, không thấy mưa rõ; xe buýt nằm ngang đường ở khúc cua, nhưng mật độ thấp và thiếu xe con phía trước cũng như người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, bổ sung xe con và điều chỉnh vị trí người đi bộ băng ngang trước đầu xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Trời tối, không thấy mưa rõ; xe buýt nằm ngang đường gần tường gạch, mật độ thấp và thiếu xe con phía trước cũng như người khuất sau xe.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, bổ sung xe con và chỉnh người đi bộ băng ngang rõ phía trước đầu xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Trời tối, mưa không rõ; xe buýt nằm gần ngang đường cạnh dãy nhà, mật độ thấp và thiếu xe con phía trước cũng như người khuất sau xe.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, bổ sung xe con và chỉnh người đi bộ băng ngang rõ phía trước đầu xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Trời tối, mưa chưa rõ; có xe buýt nằm ngang đường và `car` bị che khuất một phần phía sau/bên trái, nhưng thiếu xe con phía trước rõ ràng và mật độ thấp.
- Nhận xét nhãn: Box và mask chính của `bus #1` và `person #3` sát vật thể, nhãn xe khuất chỉ hiện phần nhỏ nên giữ.
- Cần cải thiện kịch bản: Tăng độ rõ của mưa, đưa xe con vào vị trí phía trước rõ hơn và chỉnh người đi bộ băng ngang trước đầu xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Trời tối, mưa chưa rõ; có xe buýt nằm ngang đường và `car #14` ở phía trước bên phải, nhưng người đi bộ đứng gần thân xe và mật độ tổng thể còn thấp.
- Nhận xét nhãn: Box và mask của `bus #1`, `person #3` và `car #14` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Tăng độ rõ của mưa, tăng mật độ xe/người và đưa người đi bộ băng ngang rõ phía trước đầu xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Trời tối, vệt mưa chưa rõ; xe buýt nằm ngang đường cạnh dãy nhà và tường gạch, mật độ thấp và thiếu xe con phía trước/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ mưa, thêm xe con phía trước và điều chỉnh người đi bộ băng ngang trước đầu xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Trời tối, không thấy mưa rõ; xe buýt nằm ngang đường, có thêm `person #7` đứng trên vỉa hè bên phải nhưng thiếu xe con phía trước và mật độ còn thấp.
- Nhận xét nhãn: Box và mask của `bus #1`, `person #3` và `person #7` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, bổ sung xe con và điều chỉnh vị trí người đi bộ băng ngang rõ trước đầu xe buýt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trời tối, mưa không rõ; xe buýt nằm ngang đường gần cấu trúc cầu vượt/tường rào, mật độ thấp và chưa có xe con phía trước hay người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Tăng độ rõ của mưa, thêm xe con phía trước và đưa người đi bộ băng ngang trước đầu xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Trời tối, mưa chưa rõ; xe buýt nằm ngang đường trên đoạn đường có vạch kẻ rẽ, mật độ thấp và thiếu xe con/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ mưa, bổ sung xe con phía trước và chỉnh người đi bộ băng ngang rõ phía trước xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Trời tối, không thấy mưa rõ; xe buýt nằm ngang đường tại khu vực có đèn giao thông và tòa nhà, mật độ thấp và thiếu xe con/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa, thêm xe con phía trước và điều chỉnh người đi bộ băng ngang trước đầu xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Trời tối, không thấy mưa rõ; xe buýt nằm gần ngang đường dưới cầu vượt/kết cấu bê tông, mật độ thấp và thiếu xe con/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, bổ sung xe con phía trước và điều chỉnh người đi bộ băng ngang trước đầu xe buýt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Trời tối, mưa không rõ; xe buýt nằm ngang đường kèm `car #4` ở phía sau bên trái, nhưng thiếu xe con phía trước và mật độ tổng thể còn thấp.
- Nhận xét nhãn: Box và mask của `bus #1`, `person #3` và `car #4` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ mưa, đặt xe con ở vị trí phía trước hợp lý hơn và đưa người đi bộ băng ngang trước đầu xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Khung cảnh tối như khu vực hầm/mái che, không thấy mưa rõ; xe buýt nằm ngang đường, mật độ thấp và thiếu xe con/người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Đưa cảnh ra khu vực ngoài trời thấy rõ mưa, bổ sung xe con phía trước và chỉnh hướng băng ngang của người đi bộ.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Trời tối, vệt mưa chưa rõ; xe buýt nằm ngang đường gần công trình/cầu vượt, mật độ thấp và chưa có xe con phía trước hay người khuất.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa, thêm xe con phía trước và điều chỉnh người đi bộ băng ngang trước đầu xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Khung cảnh tối dưới hầm/khu có cột bê tông, không thấy mưa rõ; cột bê tông che khuất một phần lớn thân xe buýt (`vis=0.66`), mật độ thấp.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` khớp phần hiển thị, nên giữ.
- Cần cải thiện kịch bản: Chọn vị trí spawn thoáng ngoài trời để thấy rõ mưa và không bị cột lớn che ngang thân xe buýt, kèm xe con và người băng ngang rõ.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Trời tối, mưa chưa rõ; xe buýt nằm ngang đường ngay vạch kẻ đường bộ kèm xe con phía trước (`car #6` hơi khuất bên phải), mật độ còn thấp.
- Nhận xét nhãn: Box và mask của `bus #1`, `person #3` và `car #6` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, tăng mật độ xe/người và chỉnh người đi bộ băng ngang rõ hơn trước đầu xe buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Trời tối, mưa chưa rõ; xe buýt nằm ngang đường dưới cầu vượt kèm `car #4` ở xa bên trái, nhưng thiếu xe con phía trước và mật độ còn thấp.
- Nhận xét nhãn: Box và mask của `bus #1`, `person #3` và `car #4` bám sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ mưa, đặt xe con ở vị trí phía trước hợp lý hơn và chỉnh người đi bộ băng ngang trước đầu xe buýt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Khung cảnh tối ở khu vực có tường/vách chắn sát bên trái, không thấy mưa rõ; đầu/phần bên trái xe buýt bị che khuất một phần (`vis=0.80`), mật độ thấp.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` khớp phần hiển thị, nên giữ.
- Cần cải thiện kịch bản: Chọn vị trí spawn thoáng ngoài trời để thấy rõ mưa và không bị che khuất thân xe, kèm xe con và người băng ngang rõ.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Trời tối, mưa không rõ; xe buýt nằm ngang đường cạnh tòa nhà, có thêm người ở bên phải (`person` trên vỉa hè) nhưng thiếu xe con phía trước và mật độ còn thấp.
- Nhận xét nhãn: Box và mask của `bus #1`, `person #3` và người bên phải sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, bổ sung xe con phía trước và chỉnh hướng băng ngang của người đi bộ trước đầu xe buýt.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Trời tối, không thấy mưa rõ; xe buýt nằm ngang đường gần cột đèn/góc giao lộ, mật độ thấp và thiếu xe con phía trước cũng như người khuất sau xe.
- Nhận xét nhãn: Box và mask của `bus #1` và `person #3` sát vật thể, nên giữ.
- Cần cải thiện kịch bản: Làm rõ hiệu ứng mưa, bổ sung xe con phía trước và điều chỉnh người đi bộ băng ngang rõ trước đầu xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Trời tối, mưa chưa rõ; xe buýt nằm ngang đường cạnh tường rào, có một nhãn xe khuất (`vis=0.00`) gần gầm xe nhưng thiếu xe con phía trước rõ ràng và mật độ còn thấp.
- Nhận xét nhãn: Box và mask chính của `bus #1` và `person #3` sát vật thể, nhãn xe khuất gần gầm ít giá trị nên giữ tổng thể.
- Cần cải thiện kịch bản: Tăng độ rõ của mưa, đặt xe con ở vị trí phía trước rõ hơn và chỉnh người đi bộ băng ngang trước đầu xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  - Hiệu ứng mưa/hạt mưa không nhìn thấy rõ dù yêu cầu mưa 42
  - Mật độ xe và người đi bộ rất thấp cùng cảnh chưa đa dạng (chủ yếu chỉ có 1 xe buýt và 1–2 đối tượng)
  - Vị trí/hướng người đi bộ chưa thể hiện rõ hành động băng ngang phía trước đầu xe buýt và thiếu người khuất sau xe.

- Tình huống còn thiếu: Người đi bộ băng ngang rõ rệt ngay phía trước đầu xe buýt, người đi bộ khuất sau xe buýt ở một số frame, xe con phía trước xuất hiện rõ ràng và đều đặn hơn, cùng hiệu ứng mưa/mặt đường ướt dễ nhận biết hơn.

- Đề xuất kịch bản cho lần chạy sau: Tăng độ hiển thị của mưa/sương mù và độ bóng ướt mặt đường, tránh spawn xe buýt bị cột bê tông/cây che khuất lớn, đặt người đi bộ băng ngang phía trước đầu xe buýt kèm thêm người khuất sau xe, và tăng mật độ xe con/người đi bộ chạy tự do để các frame đa dạng hơn.
