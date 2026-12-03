```plantuml
@startuml
|Nam trên remote GitHub|
start
:Initialize the repo (with README.md, .gitignore files);
:Tạo branch feat/your-feature-name từ main;
|Nam trong Eclipse ADT|
:Tạo package rỗng;
:Link package vừa tạo với nhánh feat/your-feature-name;
if (cần chạy code nhánh main?) then (yes)
:switch qua main;
endif
:Tạo/Chỉnh sửa code;
:Push code lên remote;
|Nam dưới local machine|
:Pull code từ remote về;
:Dùng các feature cao cấp hơn của Git (nếu cần);
stop
@enduml
```