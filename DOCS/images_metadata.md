# КАТАЛОГ ДЛЯ РАБОТЫ С SEAWEED
## 1. проверка соединения fastapi и seaweed (из контейнера fastapi)
    docker compose exec -it app sh (из директории)
    python -c "import urllib.request; print(urllib.request.urlopen('http://seaweedfs_master:9333/cluster/status').read())"
    python -c "import urllib.request; print(urllib.request.urlopen('http://seaweedfs_master:9333/dir/assign').read())"
    python -c "import urllib.request; print(urllib.request.urlopen('http://seaweedfs_master:9333/dir/status').read())"
    b'{"Topology":{"Max":500,"Free":500,"DataCenters":[{"Id":"dc1","Racks":[{"Id":"rack1","DataNodes":[{"Url":"seaweedfs_volume:8080","PublicUrl":"https://abc8888.ru","Volumes":0,"EcShards":0,"Max":500,"VolumeIds":" "}]}]}],"Layouts":[{"replication":"001","ttl":"","writables":null,"collection":"","diskType":"hdd"}]},"TopologyId":"21342b0c-c6f7-47f5-ab3f-5876dd1e8ec7","Version":"30GB 4.22 0b3cc8d12"}'
## 2. создание таблицы в clickhouse
### 2.1. Создаем таблицу метаданных ()
CREATE TABLE default.images_metadata
(
    `fid_thumb` String,
    `fid` String,
    `table` LowCardinality(String),
    `size_bytes` UInt32,
    `thumb_size_bytes` UInt32,
    `mime_type` LowCardinality(String),
    `tags` String,
    `data_hash` UInt64, 
    `inserted_at` DateTime64(3) DEFAULT now64(3),
    `is_deleted` UInt8 DEFAULT 0,
    `approved` UInt8 DEFAULT 0,
    INDEX idx_hash data_hash TYPE minmax GRANULARITY 1,
    INDEX idx_tags_text tags TYPE text(
        tokenizer = splitByNonAlpha,
        preprocessor = normalize_text(tags)
    ) GRANULARITY 100000000,
    INDEX idx_approved approved TYPE set(8) GRANULARITY 4
)
ENGINE = ReplacingMergeTree(inserted_at)
PARTITION BY toYYYYMM(inserted_at)
ORDER BY fid
TTL inserted_at + toIntervalDay(10) WHERE is_deleted = 1
SETTINGS index_granularity = 8192;

#### ( GRANULARITY 1000000000 - для этого индекса это ИДЕАЛЬНО! ЭТО НЕ ОШИБКА!)
#### -- ОЧИСТКА ЧЕРЕЗ 10 ДНЕЙ ПОСЛЕ УДАЛЕНИЯ (НО ЭТО ТОЖЕ НЕ УДАЛЕНИИЕ А МЯГКОЕ УДАЛЕНИЕ)
    TTL inserted_at + toIntervalDay(10) WHERE is_deleted = 1

### 2.2. Создаем view default.images_metadata_active (скрывает удаленные записи)
CREATE VIEW images_metadata_active AS
SELECT * FROM images_metadata FINAL WHERE is_deleted = 0;

## 3. поисковые запросы по тэгам (произвольный текст - индекс очистит сам)
-- Поиск строк, содержащих тег "москва" (регистр и знаки препинания в запросе не важны)
SELECT * 
FROM default.images_metadata 
WHERE hasToken(tags, 'Москва');

-- Поиск строк, содержащих сразу несколько тегов в любом порядке
SELECT * 
FROM default.images_metadata 
WHERE hasAllTokens(tags, 'вкусный кофе');
