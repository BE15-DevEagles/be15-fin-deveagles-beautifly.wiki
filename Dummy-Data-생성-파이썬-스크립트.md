> 담당자: 박양하
## Installation
필요 라이브러리 설치
```python
pip install faker
```
## 더미 데이터 생성 명령어
```python
python <파일명>.py --customers <고객 생성수> --reservations-per-customer <고객당 평균 방문 수> --output <출력할 파일명>.sql
# 파일명 파라미터 미입력시 기본값 'dummy_data.sql'로 설정됨.
```
예제
```python
python faker_dummy_data_generator.py --customers 12000 --reservations-per-customer 5 --output faker_dummy_data.sql
```

## 파이썬 스크립트
```python
import random
import datetime
from datetime import timedelta
import argparse
from faker import Faker
from faker.providers import BaseProvider

fake = Faker('ko_KR')

class KoreanHairSalonProvider(BaseProvider):
    primary_services = ['헤어컷', '펌', '염색', '클리닉', '매직스트레이트', '트리트먼트']
    primary_products = ['헤어제품', '스타일링제품', '케어제품', '샴푸/린스', '헤어오일', '헤어왁스']
    
    secondary_services = {
        '헤어컷': ['기본컷', '레이어드컷', '투블럭', '크롭컷', '사이드뱅', '리젠트컷', '댄디컷', '울프컷', '상고머리', '학생컷'],
        '펌': ['볼륨펌', 'C컬펌', 'S컬펌', '쉐도우펌', '스핀펌', '가르마펌', '물결펌', '러블리펌', '허쉬펌', '애즈펌'],
        '염색': ['전체염색', '뿌리염색', '하이라이트', '옴브레', '발레아쥬', '애쉬브라운', '블랙염색', '브라운염색', '블론드'],
        '클리닉': ['두피클리닉', '모발클리닉', '손상케어', '집중케어', '영양케어', '수분케어', '단백질케어'],
        '매직스트레이트': ['전체매직', '부분매직', '볼륨매직', '자연매직', '프리미엄매직'],
        '트리트먼트': ['영양트리트먼트', '수분트리트먼트', '단백질트리트먼트', '케라틴트리트먼트']
    }
    
    secondary_products = {
        '헤어제품': ['샴푸', '컨디셔너', '트리트먼트', '헤어팩', '헤어마스크'],
        '스타일링제품': ['헤어왁스', '헤어젤', '헤어스프레이', '헤어폼', '헤어크림'],
        '케어제품': ['헤어오일', '헤어세럼', '헤어에센스', '헤어미스트', '헤어토닉'],
        '샴푸/린스': ['드라이샴푸', '퍼플샴푸', '클래리파잉샴푸', '모이스처샴푸', '볼륨샴푸'],
        '헤어오일': ['아르간오일', '마룰라오일', '호호바오일', '코코넛오일', '아몬드오일'],
        '헤어왁스': ['매트왁스', '글로시왁스', '하드왁스', '소프트왁스', '파이버왁스']
    }
    
    hair_shops = ['뷰티플라이 강남점', '헤어스토리 홍대점', '살롱드파리 명동점', '프리미엄헤어 판교점', '모던살롱 신촌점']
    customer_memos = ['정기관리', '단골고객', '신규고객', '추천고객', '이벤트참여', '재방문예정', 'VIP고객', '민감성두피']
    payment_methods = ['CARD', 'CASH', 'NAVER_PAY', 'SESSION_PASS', 'PREPAID_PASS', 'LOCAL']
    sales_memos = ['정기서비스', '프리미엄케어', '이벤트할인', '단골할인', '신규고객할인', '추천할인', '회원권사용', '현금결제할인']
    
    def primary_service(self):
        return self.random_element(self.primary_services)
    
    def primary_product(self):
        return self.random_element(self.primary_products)
    
    def secondary_service(self, primary_service):
        return self.random_element(self.secondary_services.get(primary_service, ['기본서비스']))
    
    def secondary_product(self, primary_product):
        return self.random_element(self.secondary_products.get(primary_product, ['기본제품']))
    
    def hair_shop_name(self):
        return self.random_element(self.hair_shops)
    
    def customer_memo(self):
        return self.random_element(self.customer_memos)
    
    def payment_method(self):
        return self.random_element(self.payment_methods)
    
    def sales_memo(self):
        return self.random_element(self.sales_memos)
    
    def korean_phone(self):
        return f"010{self.random_int(min=10000000, max=99999999)}"
    
    def service_price(self):
        return self.random_int(min=20000, max=200000)
    
    def product_price(self):
        return self.random_int(min=5000, max=80000)
    
    def service_time(self):
        return self.random_int(min=30, max=240)

fake.add_provider(KoreanHairSalonProvider)

class CompleteDataGenerator:
    def __init__(self):
        self.fake = fake
        self.num_shops = 5
        self.acquisition_channels = [1, 2, 3, 4, 5]
        self.reservation_statuses = ['CONFIRMED', 'PENDING', 'NO_SHOW', 'CBC', 'CBS', 'PAID']
        self.shop_staff_mapping = {}
        self.shop_grade_mapping = {}
        self.shop_primary_mapping = {}
        self.primary_secondary_mapping = {}

    def generate_shops(self):
        shops = []
        for i in range(1, self.num_shops + 1):
            shop = {
                'shop_id': i,
                'shop_name': self.fake.hair_shop_name(),
                'address': self.fake.address(),
                'detail_address': self.fake.building_name(),
                'phone_number': self.fake.korean_phone(),
                'business_number': f"{random.randint(100,999)}{random.randint(10,99)}{random.randint(10000,99999)}",
                'industry_id': 1,
                'incentive_status': random.choice([0, 1]),
                'reservation_term': random.choice([15, 30, 60]),
                'shop_description': f"프리미엄 헤어살롱",
                'created_at': self.fake.date_time_between(start_date='-1y', end_date='now'),
                'modified_at': self.fake.date_time_between(start_date='-1y', end_date='now')
            }
            shops.append(shop)
        return shops

    def generate_staff(self):
        staff_list = []
        staff_id = 1
        
        for shop_id in range(1, self.num_shops + 1):
            shop_staff = []
            for i in range(3):
                staff = {
                    'staff_id': staff_id,
                    'shop_id': shop_id,
                    'login_id': f"staff{staff_id}",
                    'grade': random.choice(['SENIOR', 'JUNIOR', 'MANAGER']),
                    'email': self.fake.email(),
                    'password': 'hashed_password',
                    'staff_status': 'OWNER' if i == 0 else 'STAFF',
                    'staff_name': self.fake.name(),
                    'phone_number': self.fake.korean_phone(),
                    'joined_date': self.fake.date_between(start_date='-2y', end_date='now'),
                    'color_code': self.fake.color(),
                    'created_at': self.fake.date_time_between(start_date='-2y', end_date='now'),
                    'modified_at': self.fake.date_time_between(start_date='-2y', end_date='now'),
                    'staff_description': random.choice(['원장', '실장', '디자이너', '스타일리스트'])
                }
                staff_list.append(staff)
                shop_staff.append(staff_id)
                staff_id += 1
            self.shop_staff_mapping[shop_id] = shop_staff
        return staff_list

    def generate_customer_grades(self):
        grades = []
        grade_id = 1
        grade_names = ['Bronze', 'Silver', 'Gold', 'VIP']
        
        for shop_id in range(1, self.num_shops + 1):
            shop_grades = []
            for grade_name in grade_names:
                grade = {
                    'customer_grade_id': grade_id,
                    'customer_grade_name': grade_name,
                    'discount_rate': random.randint(0, 20),
                    'shop_id': shop_id
                }
                grades.append(grade)
                shop_grades.append(grade_id)
                grade_id += 1
            self.shop_grade_mapping[shop_id] = shop_grades
        return grades

    def generate_primary_items(self):
        primary_items = []
        primary_id = 1
        
        for shop_id in range(1, self.num_shops + 1):
            shop_primaries = []
            
            for service in KoreanHairSalonProvider.primary_services:
                primary = {
                    'primary_item_id': primary_id,
                    'shop_id': shop_id,
                    'primary_item_name': service,
                    'category': 'SERVICE',
                    'created_at': self.fake.date_time_between(start_date='-1y', end_date='now')
                }
                primary_items.append(primary)
                shop_primaries.append(primary_id)
                primary_id += 1
            
            for product in KoreanHairSalonProvider.primary_products:
                primary = {
                    'primary_item_id': primary_id,
                    'shop_id': shop_id,
                    'primary_item_name': product,
                    'category': 'PRODUCT',
                    'created_at': self.fake.date_time_between(start_date='-1y', end_date='now')
                }
                primary_items.append(primary)
                shop_primaries.append(primary_id)
                primary_id += 1
            
            self.shop_primary_mapping[shop_id] = shop_primaries
        return primary_items

    def generate_secondary_items(self, primary_items):
        secondary_items = []
        secondary_id = 1
        
        for primary in primary_items:
            primary_id = primary['primary_item_id']
            primary_name = primary['primary_item_name']
            category = primary['category']
            
            secondary_list = []
            
            if category == 'SERVICE':
                if primary_name in KoreanHairSalonProvider.secondary_services:
                    for service_detail in KoreanHairSalonProvider.secondary_services[primary_name]:
                        secondary = {
                            'secondary_item_id': secondary_id,
                            'primary_item_id': primary_id,
                            'secondary_item_name': service_detail,
                            'secondary_item_price': self.fake.service_price(),
                            'is_active': 1,
                            'time_taken': self.fake.service_time(),
                            'created_at': self.fake.date_time_between(start_date='-1y', end_date='now'),
                            'modified_at': self.fake.date_time_between(start_date='-1y', end_date='now')
                        }
                        secondary_items.append(secondary)
                        secondary_list.append(secondary_id)
                        secondary_id += 1
            else:
                if primary_name in KoreanHairSalonProvider.secondary_products:
                    for product_detail in KoreanHairSalonProvider.secondary_products[primary_name]:
                        secondary = {
                            'secondary_item_id': secondary_id,
                            'primary_item_id': primary_id,
                            'secondary_item_name': product_detail,
                            'secondary_item_price': self.fake.product_price(),
                            'is_active': 1,
                            'time_taken': None,
                            'created_at': self.fake.date_time_between(start_date='-1y', end_date='now'),
                            'modified_at': self.fake.date_time_between(start_date='-1y', end_date='now')
                        }
                        secondary_items.append(secondary)
                        secondary_list.append(secondary_id)
                        secondary_id += 1
            
            self.primary_secondary_mapping[primary_id] = secondary_list
        return secondary_items

    def generate_customers(self, count, start_id=1):
        customers = []
        
        for i in range(count):
            customer_id = start_id + i
            shop_id = random.randint(1, self.num_shops)
            
            customer_grade_id = random.choice(self.shop_grade_mapping[shop_id])
            staff_id = random.choice(self.shop_staff_mapping[shop_id])
            channel_id = random.choice(self.acquisition_channels)
            
            created_at = self.fake.date_time_between(start_date='-2y', end_date='now')
            recent_visit_date = self.fake.date_between(start_date=created_at.date(), end_date=datetime.date.today())
            
            visit_count = random.randint(1, 50)
            total_revenue = visit_count * random.randint(30000, 250000)
            noshow_count = random.randint(0, max(1, visit_count // 10))
            
            birthdate = self.fake.date_of_birth(minimum_age=15, maximum_age=70)
            
            marketing_consented_at = None
            if random.choice([True, False]):
                marketing_consented_at = self.fake.date_time_between(start_date=created_at, end_date='now')
            
            last_message_sent_at = None
            if random.choice([True, False]):
                last_message_sent_at = self.fake.date_time_between(start_date=created_at, end_date='now')
            
            customer = {
                'customer_id': customer_id,
                'customer_grade_id': customer_grade_id,
                'shop_id': shop_id,
                'staff_id': staff_id,
                'customer_name': self.fake.name(),
                'phone_number': self.fake.korean_phone(),
                'memo': self.fake.customer_memo(),
                'visit_count': visit_count,
                'total_revenue': total_revenue,
                'recent_visit_date': recent_visit_date,
                'birthdate': birthdate,
                'noshow_count': noshow_count,
                'gender': random.choice(['M', 'F']),
                'marketing_consent': 1 if marketing_consented_at else 0,
                'marketing_consented_at': marketing_consented_at,
                'notification_consent': random.choice([0, 1]),
                'last_message_sent_at': last_message_sent_at,
                'channel_id': channel_id,
                'created_at': created_at,
                'modified_at': created_at
            }
            customers.append(customer)
        return customers

    def generate_reservations(self, customers, reservations_per_customer=3):
        reservations = []
        reservation_id = 1
        
        for customer in customers:
            num_reservations = random.randint(1, reservations_per_customer)
            
            for _ in range(num_reservations):
                reservation_start = self.fake.date_time_between(start_date=customer['created_at'], end_date='now')
                duration_hours = random.randint(1, 4)
                reservation_end = reservation_start + timedelta(hours=duration_hours)
                created_at = reservation_start - timedelta(hours=random.randint(1, 72))
                
                service_type = self.fake.primary_service()
                staff_memo = self.fake.secondary_service(service_type)
                
                # PAID 상태를 95% 확률로 설정
                if random.random() < 0.95:
                    status = 'PAID'
                else:
                    status = random.choice(['CONFIRMED', 'PENDING', 'NO_SHOW', 'CBC', 'CBS'])
                
                reservation = {
                    'reservation_id': reservation_id,
                    'staff_id': customer['staff_id'],
                    'shop_id': customer['shop_id'],
                    'customer_id': customer['customer_id'],
                    'reservation_status_name': status,
                    'staff_memo': staff_memo,
                    'reservation_memo': service_type,
                    'reservation_start_at': reservation_start,
                    'reservation_end_at': reservation_end,
                    'created_at': created_at,
                    'modified_at': created_at
                }
                reservations.append(reservation)
                reservation_id += 1
        return reservations

    def generate_reservation_details(self, reservations, secondary_items):
        reservation_details = []
        detail_id = 1
        
        shop_secondaries = {}
        for secondary in secondary_items:
            for primary_id, secondary_list in self.primary_secondary_mapping.items():
                if secondary['secondary_item_id'] in secondary_list:
                    for shop_id, primary_list in self.shop_primary_mapping.items():
                        if primary_id in primary_list:
                            if shop_id not in shop_secondaries:
                                shop_secondaries[shop_id] = []
                            shop_secondaries[shop_id].append(secondary['secondary_item_id'])
                            break
                    break
        
        for reservation in reservations:
            shop_id = reservation['shop_id']
            
            if shop_id in shop_secondaries and shop_secondaries[shop_id]:
                secondary_item_id = random.choice(shop_secondaries[shop_id])
                
                detail = {
                    'reservation_detail_id': detail_id,
                    'reservation_id': reservation['reservation_id'],
                    'secondary_item_id': secondary_item_id
                }
                reservation_details.append(detail)
                detail_id += 1
                
                if random.random() < 0.3 and len(shop_secondaries[shop_id]) > 1:
                    additional_items = [item for item in shop_secondaries[shop_id] if item != secondary_item_id]
                    if additional_items:
                        additional_item_id = random.choice(additional_items)
                        additional_detail = {
                            'reservation_detail_id': detail_id,
                            'reservation_id': reservation['reservation_id'],
                            'secondary_item_id': additional_item_id
                        }
                        reservation_details.append(additional_detail)
                        detail_id += 1
        return reservation_details

    def generate_sales_targets(self, staff_list):
        sales_targets = []
        target_id = 1
        
        for staff in staff_list:
            for year in [2023, 2024]:
                for month in range(1, 13):
                    if year == 2024 and month > datetime.datetime.now().month:
                        continue
                    
                    target = {
                        'target_id': target_id,
                        'staff_id': staff['staff_id'],
                        'shop_id': staff['shop_id'],
                        'membership': random.choice([0, 1]),
                        'service': random.choice([0, 1]),
                        'sales': random.randint(3000000, 15000000),
                        'target_year': year,
                        'target_month': month,
                        'apply_status': random.choice([0, 1])
                    }
                    sales_targets.append(target)
                    target_id += 1
        return sales_targets

    def generate_sales(self, reservations, secondary_items):
        sales_list = []
        sales_id = 1
        
        shop_secondaries = {}
        for secondary in secondary_items:
            for primary_id, secondary_list in self.primary_secondary_mapping.items():
                if secondary['secondary_item_id'] in secondary_list:
                    for shop_id, primary_list in self.shop_primary_mapping.items():
                        if primary_id in primary_list:
                            if shop_id not in shop_secondaries:
                                shop_secondaries[shop_id] = []
                            shop_secondaries[shop_id].append(secondary)
                            break
                    break
        
        for reservation in reservations:
            if reservation['reservation_status_name'] == 'PAID':
                shop_id = reservation['shop_id']
                
                if shop_id in shop_secondaries and shop_secondaries[shop_id]:
                    selected_items = random.sample(
                        shop_secondaries[shop_id], 
                        min(random.randint(1, 3), len(shop_secondaries[shop_id]))
                    )
                    
                    total_retail_price = sum(item['secondary_item_price'] for item in selected_items)
                    discount_rate = random.randint(0, 20)
                    discount_amount = int(total_retail_price * discount_rate / 100)
                    total_amount = total_retail_price - discount_amount
                    
                    sale = {
                        'sales_id': sales_id,
                        'customer_id': reservation['customer_id'],
                        'staff_id': reservation['staff_id'],
                        'shop_id': reservation['shop_id'],
                        'reservation_id': reservation['reservation_id'],
                        'payment_method': self.fake.payment_method(),
                        'discount_rate': discount_rate,
                        'retail_price': total_retail_price,
                        'discount_amount': discount_amount,
                        'total_amount': total_amount,
                        'sales_memo': self.fake.sales_memo(),
                        'sales_date': reservation['reservation_start_at'],
                        'is_refunded': random.choice([0, 0, 0, 0, 1]),
                        'created_at': reservation['reservation_start_at'],
                        'modified_at': reservation['reservation_start_at']
                    }
                    sales_list.append(sale)
                    sales_id += 1
        return sales_list

    def export_to_sql(self, shops, staff_list, customer_grades, primary_items, secondary_items, customers, reservations, reservation_details, sales_targets, sales_list, filename):
        with open(filename, 'w', encoding='utf-8') as f:
            # 샵 데이터
            f.write("INSERT INTO shop (owner_id, shop_name, address, detail_address, phone_number, business_number, industry_id, incentive_status, reservation_term, shop_description, created_at, modified_at) VALUES\n")
            for i, shop in enumerate(shops):
                sql_line = f"(NULL, '{shop['shop_name']}', '{shop['address']}', '{shop['detail_address']}', '{shop['phone_number']}', '{shop['business_number']}', {shop['industry_id']}, {shop['incentive_status']}, {shop['reservation_term']}, '{shop['shop_description']}', '{shop['created_at']}', '{shop['modified_at']}')"
                if i == len(shops) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 직원 데이터
            f.write("INSERT INTO staff (shop_id, login_id, grade, email, password, staff_status, staff_name, phone_number, profile_url, joined_date, left_date, color_code, created_at, modified_at, staff_description) VALUES\n")
            for i, staff in enumerate(staff_list):
                sql_line = f"({staff['shop_id']}, '{staff['login_id']}', '{staff['grade']}', '{staff['email']}', '{staff['password']}', '{staff['staff_status']}', '{staff['staff_name']}', '{staff['phone_number']}', NULL, '{staff['joined_date']}', NULL, '{staff['color_code']}', '{staff['created_at']}', '{staff['modified_at']}', '{staff['staff_description']}')"
                if i == len(staff_list) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 고객 등급 데이터
            f.write("INSERT INTO customer_grade (customer_grade_name, discount_rate, shop_id) VALUES\n")
            for i, grade in enumerate(customer_grades):
                sql_line = f"('{grade['customer_grade_name']}', {grade['discount_rate']}, {grade['shop_id']})"
                if i == len(customer_grades) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 1차 상품 데이터
            f.write("INSERT INTO primary_item (shop_id, primary_item_name, category, created_at, deleted_at) VALUES\n")
            for i, primary in enumerate(primary_items):
                sql_line = f"({primary['shop_id']}, '{primary['primary_item_name']}', '{primary['category']}', '{primary['created_at']}', NULL)"
                if i == len(primary_items) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 2차 상품 데이터
            f.write("INSERT INTO secondary_item (primary_item_id, secondary_item_name, secondary_item_price, is_active, time_taken, created_at, modified_at, deleted_at) VALUES\n")
            for i, secondary in enumerate(secondary_items):
                time_taken = f"{secondary['time_taken']}" if secondary['time_taken'] else 'NULL'
                sql_line = f"({secondary['primary_item_id']}, '{secondary['secondary_item_name']}', {secondary['secondary_item_price']}, {secondary['is_active']}, {time_taken}, '{secondary['created_at']}', '{secondary['modified_at']}', NULL)"
                if i == len(secondary_items) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 고객 데이터
            f.write("INSERT INTO customer (customer_grade_id, shop_id, staff_id, customer_name, phone_number, memo, visit_count, total_revenue, recent_visit_date, birthdate, noshow_count, gender, marketing_consent, marketing_consented_at, notification_consent, last_message_sent_at, channel_id, created_at, modified_at, deleted_at) VALUES\n")
            for i, customer in enumerate(customers):
                marketing_consented_at = f"'{customer['marketing_consented_at']}'" if customer['marketing_consented_at'] else 'NULL'
                last_message_sent_at = f"'{customer['last_message_sent_at']}'" if customer['last_message_sent_at'] else 'NULL'
                
                sql_line = f"({customer['customer_grade_id']}, {customer['shop_id']}, {customer['staff_id']}, '{customer['customer_name']}', '{customer['phone_number']}', '{customer['memo']}', {customer['visit_count']}, {customer['total_revenue']}, '{customer['recent_visit_date']}', '{customer['birthdate']}', {customer['noshow_count']}, '{customer['gender']}', {customer['marketing_consent']}, {marketing_consented_at}, {customer['notification_consent']}, {last_message_sent_at}, {customer['channel_id']}, '{customer['created_at']}', '{customer['modified_at']}', NULL)"
                
                if i == len(customers) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 예약 데이터
            f.write("INSERT INTO reservation (staff_id, shop_id, customer_id, reservation_status_name, staff_memo, reservation_memo, reservation_start_at, reservation_end_at, created_at, modified_at, deleted_at) VALUES\n")
            for i, reservation in enumerate(reservations):
                sql_line = f"({reservation['staff_id']}, {reservation['shop_id']}, {reservation['customer_id']}, '{reservation['reservation_status_name']}', '{reservation['staff_memo']}', '{reservation['reservation_memo']}', '{reservation['reservation_start_at']}', '{reservation['reservation_end_at']}', '{reservation['created_at']}', '{reservation['modified_at']}', NULL)"
                
                if i == len(reservations) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 예약 상세 데이터
            f.write("INSERT INTO reservation_detail (reservation_id, secondary_item_id) VALUES\n")
            for i, detail in enumerate(reservation_details):
                sql_line = f"({detail['reservation_id']}, {detail['secondary_item_id']})"
                
                if i == len(reservation_details) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 매출 목표 데이터
            f.write("INSERT INTO sales_target (staff_id, shop_id, membership, service, sales, target_year, target_month, apply_status) VALUES\n")
            for i, target in enumerate(sales_targets):
                sql_line = f"({target['staff_id']}, {target['shop_id']}, {target['membership']}, {target['service']}, {target['sales']}, {target['target_year']}, {target['target_month']}, {target['apply_status']})"
                
                if i == len(sales_targets) - 1:
                    f.write(f"{sql_line};\n\n")
                else:
                    f.write(f"{sql_line},\n")
            
            # 매출 데이터
            if sales_list:
                f.write("INSERT INTO sales (customer_id, staff_id, shop_id, reservation_id, payment_method, discount_rate, retail_price, discount_amount, total_amount, sales_memo, sales_date, is_refunded, created_at, modified_at, deleted_at) VALUES\n")
                for i, sale in enumerate(sales_list):
                    sql_line = f"({sale['customer_id']}, {sale['staff_id']}, {sale['shop_id']}, {sale['reservation_id']}, '{sale['payment_method']}', {sale['discount_rate']}, {sale['retail_price']}, {sale['discount_amount']}, {sale['total_amount']}, '{sale['sales_memo']}', '{sale['sales_date']}', {sale['is_refunded']}, '{sale['created_at']}', '{sale['modified_at']}', NULL)"
                    
                    if i == len(sales_list) - 1:
                        f.write(f"{sql_line};\n")
                    else:
                        f.write(f"{sql_line},\n")

def main():
    parser = argparse.ArgumentParser(description='헤어샵 데이터 생성기')
    parser.add_argument('--customers', type=int, default=5000, help='생성할 고객 수')
    parser.add_argument('--reservations-per-customer', type=int, default=4, help='고객당 평균 예약 수')
    parser.add_argument('--output', type=str, default='dummy_data.sql', help='출력 파일명')
    
    args = parser.parse_args()
    
    generator = CompleteDataGenerator()
    
    print(f"헤어샵 데이터 생성 중...")
    print(f"- 고객 수: {args.customers:,}명")
    print(f"- 고객당 평균 예약: {args.reservations_per_customer}개")
    
    shops = generator.generate_shops()
    staff_list = generator.generate_staff()
    customer_grades = generator.generate_customer_grades()
    primary_items = generator.generate_primary_items()
    secondary_items = generator.generate_secondary_items(primary_items)
    
    customers = generator.generate_customers(args.customers)
    reservations = generator.generate_reservations(customers, args.reservations_per_customer)
    reservation_details = generator.generate_reservation_details(reservations, secondary_items)
    
    sales_targets = generator.generate_sales_targets(staff_list)
    sales_list = generator.generate_sales(reservations, secondary_items)
    
    generator.export_to_sql(shops, staff_list, customer_grades, primary_items, secondary_items, customers, reservations, reservation_details, sales_targets, sales_list, args.output)
    
    print(f"\n생성 완료!")
    print(f"- 샵: {len(shops)}개")
    print(f"- 직원: {len(staff_list)}명")
    print(f"- 고객등급: {len(customer_grades)}개")
    print(f"- 1차상품: {len(primary_items)}개")
    print(f"- 2차상품: {len(secondary_items)}개")
    print(f"- 고객: {len(customers):,}명")
    print(f"- 예약: {len(reservations):,}개")
    print(f"- 예약상세: {len(reservation_details):,}개")
    print(f"- 매출목표: {len(sales_targets):,}개")
    print(f"- 매출: {len(sales_list):,}개")
    print(f"- 파일: {args.output}")

if __name__ == "__main__":
    main()
```