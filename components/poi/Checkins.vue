<template>
    <div>
        <div
            v-if="poi"
            class="p-4"
            :class="vasHere ? `text-right` : `text-center`"
            :style="vasHere ? `font-size: 18px` : `font-size: 30px`"
            role="button"
            @click="checkIn"
        >
            <template v-if="vasHere">
                <font-awesome-icon
                    icon="fa-check-circle"
                    class="text-danger mr-2"
                />
                {{ $t('CHEKINS.I_WASNT_HERE') }}
            </template>
            <template v-else>
                <font-awesome-icon
                    icon="fa-check-circle"
                    class="text-success mr-2"
                />
                {{ $t('CHEKINS.I_WAS_HERE') }}!
            </template>
        </div>
        <super-gallery
            v-if="images.length"
            :images="images"
            :max-height-of-row="150"
        />
    </div>
</template>

<script>
    import { Request } from 'laravel-request-utils';
    import SuperGallery from '../SuperGallery.vue';

    export default {
        name: 'Checkins',
        components: { SuperGallery },
        props: {
            poi: {
                type: [Object, Boolean],
                required: false,
                default: false,
            },
            user: {
                type: [Object, Boolean],
                required: false,
                default: false,
            },
        },
        emits: ['loaded'],
        data() {
            return {
                checkins: [],
            };
        },
        computed: {
            url() {
                if (this.poi) {
                    return this.poi.id ? `/api/poi/${this.poi.id}/checkins` : null;
                }
                return this.user.username ? `/api/user/${this.user.username}/checkins` : null;
            },
            vasHere() {
                return !!(this.poi && this.$auth.loggedIn
                    && this.checkins.some((checkin) => checkin.user.username === this.$auth.user.username));
            },
            images() {
                return this.checkins.map((checkin) => {
                    const image = (this.poi ? checkin.user : checkin.poi).images[0];
                    if (!image) {
                        return null;
                    }
                    if (this.poi) {
                        return { ...image, href: `/user/${checkin.user.username}`, copyright: checkin.user.username };
                    }
                    return { ...image, href: `/poi/${checkin.poi.id}`, place: checkin.poi.name };
                })
                    .filter((item) => item);
            },
        },
        watch: {
            url() {
                this.checkins = [];
                this.$emit('loaded', 0);
                this.load();
            },
        },
        mounted() {
            this.load();
        },
        methods: {
            async load() {
                const { url } = this;
                if (!url) {
                    return;
                }
                const { data } = await this.$axios.$get(url);
                // пока грузили, могли перейти на другую страницу
                if (url === this.url) {
                    this.checkins = data;
                    this.$emit('loaded', data.length);
                }
            },
            checkIn() {
                if (this.$auth.user) {
                    Request.getInstance().patch(`/api/checkin/${this.poi.id}`)
                        .then(async () => {
                            const wasHere = this.vasHere;
                            await this.load();
                            if (!wasHere) {
                                this.$message.success(this.$t('CHEKINS.SUCCESS_CHECKIN'));
                            }
                        });
                } else {
                    this.$message.warning(this.$t('UI.LOG_IN_FIRST'));
                }
            },
        },
    };
</script>

<style scoped>

</style>
