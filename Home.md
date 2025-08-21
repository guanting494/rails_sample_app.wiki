```mermaid
graph TD
    A["ZenUnivAPITestsController#reset_school_chapter_progress"] --> B{"是否为开启模拟的开发环境?"};

    B -->|是 (Yes)| C["创建模拟章节数据<br>create_mock_chapter_with_sections"];
    B -->|否 (No)| D["获取真实章节数据<br>fetch_chapter method"];

    D --> E["ServiceV3::Chapter.new.get"];

    E --> F{"根据 chapter_id 决定服务<br>determine_query_microservice"};

    F -->|"chapter_id >= 50000<br>:dentaku"| G["进入 Dentaku 路径<br>get_zen_univ method"];
    F -->|"chapter_id < 50000<br>:soroban"| H["进入 Soroban 路径"];

    G --> I["get_dentaku_chapter_response"];
    I --> J["Dentaku::ClientHelper.new"];
    J --> K["chapter_service.get_chapter_detail<br>(gRPC 调用)"];
    K --> L["Zane::Dentaku::Study::Client"];
    L --> M["外部 Dentaku 服务<br>(External Dentaku Service)"];

    M --> N["返回章节、进度、作业等<br>GetChapterDetailResponse"];
    N --> O["构造 Chapter 对象<br>Models::Chapter.from_dentaku_chapter"];

    H --> P["soroban_allow_use! 验证"];
    P --> Q["get_chapter_response<br>@soroban_contents_api.get_chapter"];
    Q --> R["OpenAPIClient::SorobanV3Front"];
    R --> S["外部 Soroban 服务<br>(HTTP API Call)"];
    S --> T["返回课程、章节、小节等<br>Chapter Response"];
    T --> U["获取章节进度<br>get_chapter_progress"];
    U --> V["返回章节进度<br>Chapter Progress Response"];
    V --> W["构造 Chapter 对象<br>Models::Chapter.from_soroban_chapter"];

    O --> X["返回包含小节(sections)的<br>Models::Chapter 对象"];
    W --> X;
    C --> Y["返回包含模拟小节(sections)的<br>OpenStruct 对象"];

    X --> Z["遍历所有小节并重置播放位置"];
    Y --> Z;

    style A fill:#e1f5fe
    style E fill:#f3e5f5
    style G fill:#fff3e0
    style H fill:#fff3e0
    style L fill:#e8f5e8
    style R fill:#e8f5e8
    style X fill:#fce4ec
    style Y fill:#fce4ec
```