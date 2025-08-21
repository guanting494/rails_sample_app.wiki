Welcome to the rails_sample_app wiki!
```mermaid
graph TD
    A[ZenUnivAPITestsController#reset_school_chapter_progress] --> B{Rails.env.development? && ENV['ENABLE_ZENID_MOCK'] == 'true'}
    
    B -->|Yes| C[create_mock_chapter_with_sections]
    B -->|No| D[fetch_chapter method]
    
    D --> E[ServiceV3::Chapter.new.get<br/>user: @user_v2<br/>course_id: @course_id<br/>chapter_id: @chapter_id<br/>with_private: Network.private_network?]
    
    E --> F{determine_query_microservice<br/>chapter_id}
    
    F -->|chapter_id >= 50000<br/>:dentaku| G[get_zen_univ method]
    F -->|chapter_id < 50000<br/>:soroban| H[Soroban Path]
    
    G --> I[get_dentaku_chapter_response]
    I --> J[Dentaku::ClientHelper.new<br/>@dentaku_api.chapter_service]
    J --> K[chapter_service.get_chapter_detail<br/>chapter_id: hex_string<br/>user: zen_user<br/>school_term_id: optional]
    K --> L[Zane::Dentaku::Study::Client]
    L --> M[External Dentaku Service<br/>gRPC Call]
    
    M --> N[GetChapterDetailResponse<br/>chapter, chapter_progress<br/>sections, reports]
    N --> O[Models::Chapter.from_dentaku_chapter<br/>Creates Chapter with Sections]
    
    H --> P[soroban_allow_use! validation]
    P --> Q[get_chapter_response<br/>@soroban_contents_api.get_chapter]
    Q --> R[OpenAPIClient::SorobanV3Front]
    R --> S[External Soroban Service<br/>HTTP API Call]
    S --> T[Chapter Response with<br/>course, chapter, sections, lessons]
    T --> U[get_chapter_progress<br/>@soroban_user_api.get_chapter_progress]
    U --> V[Chapter Progress Response]
    V --> W[Models::Chapter.from_soroban_chapter<br/>Creates Chapter with Sections]
    
    O --> X[Return Models::Chapter<br/>with sections array]
    W --> X
    C --> Y[Return OpenStruct<br/>with mock sections]
    
    X --> Z[chapter.sections.each loop<br/>Reset playback positions]
    Y --> Z
    
    style A fill:#e1f5fe
    style E fill:#f3e5f5
    style G fill:#fff3e0
    style H fill:#fff3e0
    style L fill:#e8f5e8
    style R fill:#e8f5e8
    style X fill:#fce4ec
    style Y fill:#fce4ec
```