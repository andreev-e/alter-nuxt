<template>
    <div
        v-if="pois.length"
        ref="top"
        class="row"
    >
        <div class="col-12">
            <h2>{{ $t('AUTHORS.PUBLICATIONS') }}</h2>
        </div>
        <div class="col-12">
            <item-gallery
                :objects="pois"
                :loading="loading"
                @reload="load"
            />
        </div>
        <div class="col-12">
            <b-pagination
                v-if="meta.last_page > 1"
                v-model="page"
                :total-rows="meta.total"
                :per-page="meta.per_page"
                @change="paginate"
            />
        </div>
    </div>
</template>

<script>
    import ItemGallery from '../ItemGallery.vue';

    export default {
        name: 'UserPublications',
        components: { ItemGallery },
        props: {
            username: {
                type: String,
                required: true,
            },
        },
        data() {
            return {
                pois: [],
                meta: {},
                page: 1,
                loading: false,
            };
        },
        watch: {
            username() {
                this.pois = [];
                this.page = 1;
                this.load();
            },
        },
        mounted() {
            this.load();
        },
        methods: {
            async load() {
                const { username, page } = this;
                this.loading = true;
                const { data, meta } = await this.$axios.$get('/api/poi', {
                    params: { user: username, popular: 1, page },
                });
                // пока грузили, могли уйти на другую страницу
                if (username === this.username && page === this.page) {
                    this.pois = data;
                    this.meta = meta;
                    this.loading = false;
                }
            },
            async paginate(page) {
                this.page = page;
                await this.load();
                this.$refs.top.scrollIntoView({ behavior: 'smooth' });
            },
        },
    };
</script>
