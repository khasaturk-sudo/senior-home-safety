# 07 — مدل داده پیشنهادی

## 1. اصول طراحی
- شناسه‌های پایدار و مستقل از اطلاعات هویتی
- تفکیک تعریف شاخص از نسخه آن و از مشاهده واقعی
- نگهداری provenance برای همه داده‌ها
- soft delete فقط در موارد مجاز؛ سیاست حذف داده شخصی باید مستقل اجرا شود
- timestamp استاندارد UTC در ذخیره‌سازی و نمایش منطقه‌ای
- ثبت actor و audit برای تغییرات حساس
- tenant/organization isolation از ابتدای طراحی امنیتی لحاظ شود

## 2. موجودیت‌های اصلی
### سازمان و هویت
- organizations
- users
- organization_memberships
- roles / permissions
- assessors

### پرونده و خانه
- elderly_profiles
- consent_records
- homes
- home_access_grants
- rooms
- room_types

### ارزیابی
- assessment_sessions
- assessment_tools
- assessment_tool_versions
- indicator_domains
- indicators
- indicator_versions
- scientific_sources
- indicator_source_mappings
- instrument_mappings
- assessment_observations

### شواهد و AI
- evidence_media
- ai_detections
- ai_model_registry
- ai_review_events
- measurement_records

### یافته و اصلاح
- risk_findings
- recommendations
- corrective_action_templates
- indicator_action_links
- modification_plans
- modification_actions
- equipment_catalog
- service_catalog
- suppliers
- cost_estimates
- cost_estimate_items
- work_orders
- work_order_assignments
- work_progress_logs
- modification_evidence
- family_approvals
- expert_verifications
- reassessment_records

### گزارش و ممیزی
- reports
- report_snapshots
- audit_events
- sync_operations

## 3. روابط مهم
- هر organization چند user membership و assessor دارد.
- هر elderly_profile می‌تواند چند home داشته باشد؛ دسترسی خانواده با home_access_grants کنترل می‌شود.
- هر assessment_session متعلق به یک home و یک mode است.
- هر observation به session و indicator_version مشخص متصل است.
- هر AI detection به session، مدل نسخه‌دار و شواهد ورودی مرتبط است؛ detection جای observation تأییدشده را نمی‌گیرد.
- risk_finding می‌تواند به چند recommendation/action متصل شود.
- modification_action می‌تواند cost estimate، work order، progress log و evidence متعدد داشته باشد.
- expert_verification باید actor و معیار تأیید را ثبت کند.

## 4. فیلدهای الزامی observation
observation_id، session_id، indicator_version_id، room_id (در صورت کاربرد)، assessment_mode، source_type، value/status، method، unit، observed_at، observer_id، evidence_refs، uncertainty، review_status، reviewer_id، reviewed_at و notes.

## 5. فیلدهای AI detection
detection_id، model_id، model_version، task_type، input_evidence_id، output_label، confidence، threshold_version، inference_runtime، created_at، limitations، review_status و reviewer_decision. Confidence احتمال خطر یا اعتبار بالینی نیست و باید معنای دقیق مدل داشته باشد.

## 6. فیلدهای هزینه
cost_estimate_id، action_id، provider_id، amount، currency، unit، inclusions، exclusions، quote_reference، quoted_at، valid_until، tax/shipping/installation و status. مقدار تخمینی فاقد منبع باید از مقدار استعلام‌شده جدا باشد.

## 7. قیود داده
- FKها و CHECKها برای وضعیت‌ها و واحدهای مجاز
- uniqueness برای شناسه‌های پایدار
- ممنوعیت تغییر indicator_id پس از انتشار
- نسخه‌ها immutable پس از انتشار
- عدم حذف آبشاری سوابق ممیزی/تأیید
- محدودیت دسترسی ردیفی بر اساس organization و grant
- media object key غیرقابل حدس و private
- ممنوعیت نگهداری token یا secret در جدول‌های کاربردی

## 8. نکته مهاجرت
این سند طرح منطقی است، نه migration آماده اجرا. پیش از SQL نهایی باید DB و hosting انتخاب، الزامات tenant isolation تعیین و schema با آزمون migration/rollback بازبینی شود.
